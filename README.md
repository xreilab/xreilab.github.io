# xreilab.github.io# XRei Lab

This folder is the public website. Publish its contents at the root of the xreilab/xreilab.github.io repository with Pages serving the main branch. Keep the separate server code, private access list and invitations outside this repository.

## Updates

- For routine changes, use Login in the footer. The site retrieves public records from the lab editor on each page load. Reload an open tab after saving.
- To override a section introduction in GitHub, edit settings.js and commit to main. Available keys include welcome, projects, publications, news, gallery, funding, join, graduate, undergraduate, visitors, contact, office and phone. Remove the override to use the editor text again.
- For a design change, ask Codex to modify the XRei Lab website in this repository and check the deployment. Identify whether you want the public design, the editor, or both updated.
- app.js contains the public rendering code and bundled images. fallback.js is a public snapshot used if the editor service is unavailable. Regenerate it after removing public information. Keep custom settings.js when refreshing the exported site.
- The editor service requires hosting with a database. GitHub Pages serves static files only. Do not add authentication credentials or private member lists to this repository.
