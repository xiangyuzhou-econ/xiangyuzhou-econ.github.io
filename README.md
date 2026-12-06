# Xiangyu Zhou â€” academic website

Personal academic homepage: <https://xiangyuzhou.com/>.

Built with HTML5 and CSS, using system fonts. No build step, JavaScript, external font service, analytics or paid dependencies are required.

## Files

```text
index.html    Page content, SEO and Open Graph metadata
styles.css    Typography, colours, responsive and print layouts
favicon.svg   XZ monogram
robots.txt    Crawler instructions and sitemap location
sitemap.xml   Canonical page URL
CNAME         Existing custom domain â€” preserve this file and its content
README.md     Maintenance instructions
```

## Update the content

1. Edit `index.html` to update the introduction, research interests or education. Keep the current position consistent in the header, introduction and education entry. Update the title and description metadata when appropriate.
2. Edit the custom properties at the top of `styles.css` to change the colours or typography. The page is limited to a comfortable reading width and switches to a single-column layout on smaller screens.
3. Update the copyright year in the footer when needed. The acknowledgement links to the supplied personal homepage and opens in a new tab.
4. Commit and push to `main`. Alternatively, edit or upload the files in GitHub's web interface and commit directly to `main`. GitHub Pages publishes the repository root automatically; follow the **pages build and deployment** run in the Actions tab.
5. Visit <https://xiangyuzhou.com/> after deployment. If the previous version is cached, perform a hard refresh.

Do not change `CNAME` (`xiangyuzhou.com`), the custom domain, DNS records, or the existing Pages source (`main`, `/ (root)`). Do not commit credentials, private files or unconfirmed personal information.

## Preview locally

From the repository directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Stop the server with `Ctrl+C`. Use a local server rather than opening `index.html` directly, because asset URLs start at the site root.

Before publishing, check a desktop width, a tablet width and a narrow mobile width (including 320px). Confirm that text wraps without horizontal scrolling, links work, keyboard focus is visible and the acknowledgement opens in a new tab. Recheck `git diff -- CNAME` to confirm it is unchanged.

## Extend the site

Only add sections when there is real content to show. The existing `academic-section` layout can be reused for Research, Teaching or Contact. Give each section an `h2` with a unique ID and a matching `aria-labelledby` attribute. Add navigation when the page becomes long enough to benefit from it.

For a CV, add the approved public PDF (for example, `cv.pdf`) and link to `/cv.pdf`; include the file type in the link text. For papers, add only confirmed titles, co-authors and public files. Add new page URLs to `sitemap.xml` if the site later expands beyond one page.

To add a real academic photograph later:

1. Optimise the approved image and save it as `portrait.webp` in the repository root.
2. Add `identity--with-portrait` to the header's class list.
3. Add the following after the header's inner `div`, adjusting the dimensions to the image's actual dimensions:

```html
<img class="portrait" src="/portrait.webp" alt="Xiangyu Zhou" width="600" height="750">
```

The prepared layout places the image beside the identity on desktop and below it on mobile. Until a photograph is added, there is no placeholder or empty image column.
