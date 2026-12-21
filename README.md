# VirtuallyWired preview domain verification

This static GitHub Pages site serves Disfora's public ownership verification file at `https://virtuallywired.github.io/.well-known/disfora-verify.txt`. The blog itself deploys separately from [virtuallywired-preview](https://github.com/virtuallywired/virtuallywired-preview).

GitHub Pages publishes `main` from the repository root. Keep `.nojekyll` so GitHub serves the verification file as-is. A clean checkout needs no build step. After publishing, check that the file returns HTTP 200 with the value shown in the Disfora project and that the [blog preview](https://virtuallywired.github.io/virtuallywired-preview/) opens.

Only public verification and landing-page files belong here. The blog preview repository tracks the pilot state and how to resume it.
