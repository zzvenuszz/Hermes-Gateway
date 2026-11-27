# Project rules

- Treat `Dockerfile` and `dockerfile.vercel` as paired build definitions. Whenever a source or configuration change affects image contents, dependencies, environment variables, startup behavior, ports, or files copied into the image, apply the equivalent change to both files in the same update.
- When editing either Dockerfile, keep their shared build steps synchronized. Preserve differences only when they are explicitly platform-specific and document the reason.
