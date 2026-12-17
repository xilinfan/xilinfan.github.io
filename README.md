# Personal academic website

Built with [Quarto](https://quarto.org), published to GitHub Pages by the workflow in `.github/workflows/publish.yml`.

## One-time setup

1. Create a public repo named `xilinfan.github.io` and push these files to its `main` branch.
2. In the repo, go to **Settings → Pages → Build and deployment → Source** and pick **GitHub Actions**.
3. Replace `xilinfan` and the `[bracketed]` placeholders in `_quarto.yml` and the `.qmd` files.
4. Put your photo at `images/profile.jpg` and your CV at `files/cv.pdf`.

Every push to `main` rebuilds and publishes the site at https://xilinfan.github.io.

## Editing locally

```
quarto preview
```
