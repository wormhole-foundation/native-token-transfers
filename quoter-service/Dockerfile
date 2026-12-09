# syntax=docker/dockerfile:1.7

# Build with the repo root as context so the workspace's tsconfigs can resolve their
# `extends: "../tsconfig.*.json"` paths:
#
#   docker build -f quoter-service/Dockerfile -t ntt-quoter-service:latest .

# Build stage — compile TS to dual CJS+ESM, drop dev deps.
FROM node:24.23.0-alpine3.25@sha256:c20202e30389495313c0525dea9595a486ff2b09dda6bdf40bf95706e2498a54 AS builder
WORKDIR /app

# The workspace's tsconfigs extend the repo-root tsconfigs at `../tsconfig.*.json`.
COPY tsconfig.json tsconfig.cjs.json tsconfig.esm.json /
COPY quoter-service/package.json quoter-service/package-lock.json quoter-service/tsconfig.cjs.json quoter-service/tsconfig.esm.json ./
RUN npm ci --no-audit --no-fund

COPY quoter-service/src ./src
RUN npm run build

RUN npm prune --omit=dev


# Runtime stage — minimal image, non-root user, healthcheck.
FROM node:24.23.0-alpine3.25@sha256:c20202e30389495313c0525dea9595a486ff2b09dda6bdf40bf95706e2498a54 AS runtime
WORKDIR /app

# npm, corepack and yarn are not needed at runtime and bundle their own vulnerable deps.
RUN apk upgrade --no-cache \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
           /opt/yarn-* /usr/local/bin/yarn /usr/local/bin/yarnpkg

# Non-root user for least-privilege execution.
RUN addgroup -S quoter && adduser -S quoter -G quoter -h /app

COPY --from=builder --chown=quoter:quoter /app/node_modules ./node_modules
COPY --from=builder --chown=quoter:quoter /app/dist ./dist
COPY --from=builder --chown=quoter:quoter /app/package.json ./package.json

USER quoter

# Bind to all interfaces inside the container; the orchestrator (Azure Container
# Apps / AKS) handles network exposure. Override with QUOTER_HOST if needed.
ENV NODE_ENV=production \
    QUOTER_HOST=0.0.0.0 \
    QUOTER_PORT=3000

EXPOSE 3000

# Use node directly for the healthcheck so we don't need to install curl/wget.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.QUOTER_PORT||3000)+'/health').then(r=>{if(!r.ok)process.exit(1)}).catch(()=>process.exit(1))"

CMD ["node", "dist/esm/bin.js"]
