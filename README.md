# Portfolio

Personal portfolio site for Some Nath Kundu, a Senior Python Full-Stack Contractor (FastAPI, Django, Node.js, Kafka, ETL, AWS, local-LLM pipelines).

A static, single-page site with no build step and no JavaScript. It covers skills, open-source builds, client and earlier projects, work history, and a link to book an intro call.

## Structure

```
.
├── index.html   # all content
├── style.css    # styling, light and dark themes
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Customize

- **Content:** edit the sections in `index.html` (skills, projects, experience, contact).
- **Colors:** change the variables at the top of `style.css`. The `prefers-color-scheme: dark` block holds the dark theme.
- **Fonts:** Bricolage Grotesque and IBM Plex Sans load from Google Fonts, with system fallbacks if they don't load.

## Deploy

Any static host works (GitLab Pages, Netlify, Cloudflare Pages, GitHub Pages). For GitLab Pages, add this `.gitlab-ci.yml`:

```yaml
pages:
  stage: deploy
  script:
    - mkdir public
    - cp index.html style.css public/
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## Contact

- Book a call: https://calendly.com/webdevsom/new-meeting
- Email: webdevsom@gmail.com
- LinkedIn: https://www.linkedin.com/in/webdevsom/
- GitLab: https://gitlab.com/webdevsom