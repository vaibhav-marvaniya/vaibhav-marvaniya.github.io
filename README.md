# Portfolio redirects

Publish these files at the root of the public repository vaibhav-marvaniya.github.io.
Under Settings > Pages > Build and deployment, select Deploy from a branch,
choose main and / (root), then Save. Check the Pages deployment in Actions.

HTML pages immediately refresh to https://vaibhav.marvaniya.workers.dev/ and its
matching pages. The 404 page only forwards known routes. Query strings and
fragments are dropped. Keep vaibhav-resume.pdf as a directory containing index.html. Browsers following
the old PDF URL reach the official resume via an immediate HTML refresh.
No local PDF is stored. Direct PDF download clients may not follow HTML refreshes.
