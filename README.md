# [GitHub Stats Visualization](https://github.com/jstrieb/github-stats)

<!--
https://github.community/t/support-theme-context-for-images-in-light-vs-dark-mode/147981/84
-->
<a href="https://github.com/jstrieb/github-stats">
<img src="https://raw.githubusercontent.com/wrefgtzweve/github-stats/release/overview.svg#gh-dark-mode-only" />
<img src="https://raw.githubusercontent.com/wrefgtzweve/github-stats/release/languages.svg#gh-dark-mode-only" />
<img src="https://raw.githubusercontent.com/wrefgtzweve/github-stats/release/overview.svg#gh-light-mode-only" />
<img src="https://raw.githubusercontent.com/wrefgtzweve/github-stats/release/languages.svg#gh-light-mode-only" />
</a>

Auto-regenerates GitHub stats SVGs with GitHub Actions — no server needed.
Includes private repos and repos you've contributed to, with GitHub light/dark theme variants.

## Installation

1. Create a personal access token with `read:user` and `repo` scopes ([docs](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token)). Copy it now — it won't be shown again.
2. Use this [template](https://github.com/jstrieb/github-stats/generate) to create a fresh copy (not a fork).
3. In your copy, add a secret named `ACCESS_TOKEN` (Settings → Secrets → Actions) with your token.
   - Optional: `EXCLUDED` — comma-separated `owner/repo` to ignore
   - Optional: `EXCLUDED_LANGS` — comma-separated, e.g. `html,tex`
   - Optional: `EXCLUDE_FORKED_REPOS=true` — owned repos only
4. Run the "Generate Stats Images" workflow from the Actions tab. It re-runs every 24 hours.
5. Embed the SVGs in your README (replace `username` with your username):

```md
![](https://raw.githubusercontent.com/username/github-stats/release/overview.svg#gh-dark-mode-only)
![](https://raw.githubusercontent.com/username/github-stats/release/overview.svg#gh-light-mode-only)
![](https://raw.githubusercontent.com/username/github-stats/release/languages.svg#gh-dark-mode-only)
![](https://raw.githubusercontent.com/username/github-stats/release/languages.svg#gh-light-mode-only)
```

## Disclaimer

With a token that can read private repos, GitHub Actions logs show progress as counts only and avoid printing repository names, URLs, or raw API errors. View counts and lines-changed stats may be inaccurate due to GitHub API limits.

Star if useful.
