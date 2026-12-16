# zarpar-intranet-redirect

GitHub Pages site for **intranet.zarpar.co**. It redirects to the Zarpar Intranet at
`https://pacgpu1.tail65fcac.ts.net/zarpar/` (a PAC-UI app on the tailnet only),
keeping the path, query and hash, so `intranet.zarpar.co/#/projects` → `…/zarpar/#/projects`.

`404.html` is a copy of `index.html`, so every path redirects, not just `/`.

DNS (Hover): `CNAME intranet → wondermuttt.github.io`

Same pattern as `intranet-redirect` (intranet.henkelman.net).
