# Built by Home Assistant on the device. Keep the version in step with ../Dockerfile.
FROM oven/bun:1.5.0-alpine

WORKDIR /app
ENV NODE_ENV=production \
    DATA_DIR=/data

COPY access-app.js ./

# As root: Home Assistant writes /data/options.json and does not promise that others may read it.
ENTRYPOINT ["bun", "--no-env-file", "access-app.js"]
CMD ["run"]
