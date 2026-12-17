SMART IDENTITY RECONCILIATION STUDIO - web app

Upload this whole folder to any static host (it has no server code):
  Netlify Drop: app.netlify.com/drop  -> drag the unzipped folder here.
  GitHub Pages, Cloudflare Pages, or your own web hosting also work.
The host must serve it over HTTPS (sign-in and offline mode need it).

Install on a phone or computer:
  Android/Chrome/Edge: use the "Install app" button in the top bar.
  iPhone/iPad: Safari > Share > Add to Home Screen.

Updating: replace index.html, then change recon-v1 to recon-v2 in sw.js so devices refresh.
If you edit the <script> in index.html, its hash in the <meta> CSP tag AND in _headers must be updated.
Data never leaves the device. Settings and a changed password are saved only in that browser.
