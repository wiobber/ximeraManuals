# Build the Ximera site inside a Dev Container

This setup moves the **build** portion of the GitHub Actions workflow into a
repository-local script. It expects to be placed at the repository root, with
`package.json`, `package-lock.json`, and `tex4npm.config.js` there.

## 1. Add Node.js 22 to the Dev Container

The build image must provide:

- Node.js 22 and npm
- TeX Live's `extractbb` command

If Node.js 22 is not already installed, merge the following `features` entry
into the existing `.devcontainer/devcontainer.json` (do not replace the rest
of your existing configuration):

```json
"features": {
  "ghcr.io/devcontainers/features/node:1": {
    "version": "22"
  }
}
```

If the file already has a `features` object, add the Node feature to that
object rather than creating a second one. Rebuild the Dev Container after
changing its configuration.

For a TeX Live based image, check that `extractbb` is available inside the
container:

```sh
node --version
npm --version
command -v extractbb
```

The Node version should report `v22.x`.

## 2. Copy the build files into the repository

Copy these two files/directories to the root of your Ximera repository:

- `scripts/build-site.sh`
- `scripts/patch-tex4npm.js`

Then make the shell script executable (if needed):

```sh
chmod +x scripts/build-site.sh
```

## 3. Build

From the repository root, inside the Dev Container:

```sh
./scripts/build-site.sh
```

This runs `npm ci`, applies both package workarounds, creates any missing
`.xbb` files next to PNG/JPG/JPEG images (without touching `node_modules` or
`.git`), runs `npm run build`, adds the User Manual redirect when there is no
`dist/index.html`, and performs the workflow's sanity/reporting checks.

For quicker rebuilds after the first successful install, use:

```sh
./scripts/build-site.sh --skip-install
```

Use the normal command again after changing `package-lock.json` or when you
want a clean dependency installation.

## 4. Preview the site

Run this from the repository root inside the container:

```sh
python3 -m http.server 8000 --directory dist
```

Forward port `8000` in VS Code / your Dev Container client, then open the
forwarded local URL in a browser. Stop the server with Ctrl+C.

## Deployment

The provided workflow excerpt ends at `actions/upload-pages-artifact@v3`.
That action creates an artifact for a subsequent GitHub Actions deployment;
it does not publish the site directly. The local script therefore stops at
`dist/` and does not attempt GitHub Pages or S3 deployment. Keep the deploy
steps in GitHub Actions, where the repository permissions, OIDC token, and
secrets/variables are available.
