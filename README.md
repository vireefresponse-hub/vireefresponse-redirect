# vireefresponse.org redirect

The Lovango interpretive signs print **vireefresponse.org**, an address the organisation no longer
uses. This repository exists only to catch it and send visitors to the live site at
<https://reefresponse.org>.

GitHub Pages serves one custom domain per repository, so the main site
(github.com/bradarrington15/website) cannot also answer for this one; hence a repository of its own.

| File | Why |
| --- | --- |
| `CNAME` | Tells GitHub Pages this repository answers for `vireefresponse.org`. |
| `index.html` | Redirects, carrying the path across so a deep link still lands somewhere sensible. Canonical points at reefresponse.org; `noindex, follow` keeps the redirect out of search while passing the link on. |
| `404.html` | The same page, so *any* path on the old domain redirects rather than 404s. |

## Setup

1. Publish this repository to GitHub, then Settings - Pages - Branch `main` / root.
2. Settings - Pages - Custom domain: `vireefresponse.org`.
3. At Wix (Domains - Manage DNS Records for vireefresponse.org): replace the `185.230.63.x` A
   records with GitHub's four — `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
   `185.199.111.153` — and repoint the `www` CNAME to `bradarrington15.github.io`.
4. Tick Enforce HTTPS once GitHub issues the certificate.

This is a client-side redirect, not a 301. It is the right trade for a URL printed on signage,
where people type the address rather than follow a link. For a true 301, move the domain's
nameservers to Cloudflare and use a redirect rule there instead.
