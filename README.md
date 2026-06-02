# Personal Portfolio

Simple responsive personal portfolio built with HTML, CSS and Bootstrap.

## Preview
Open `index.html` in your browser or serve locally.

## Run locally
```bash
# from the personal-portfolio folder
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages
1. Create a new GitHub repository and push the `personal-portfolio` folder as the repo root (or the `gh-pages` branch).
2. From the repository root locally:
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```
3. In GitHub, go to Settings → Pages and select branch `main` and folder `/ (root)`, then save.

Alternatively create a `gh-pages` branch and push, then select it in Pages.

If you want, I can help create the repo and push from here — tell me the GitHub repo URL or credentials.
