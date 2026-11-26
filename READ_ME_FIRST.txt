IRCTC GitHub image update

This update adds three static PNG data previews and displays them in the README.
These are not screenshots captured from Power BI Desktop. Native Windows
rendering remains unverified. Your resume PDFs are not included in this update.

1. Extract this ZIP. The repository_files folder contains the update files.
2. In GitHub Desktop, select your IRCTC-PowerBI-Analytics repository and open
   its local folder (Repository > Show in Finder on Mac).
3. Copy README.md and MANIFEST.json from repository_files to the repository's
   top level, where its existing README.md lives. Replace those matching files.
   If you customized the old README, keep a copy of your edits first.
4. Copy the images folder into that same top level. If it already exists, add
   the three PNG files inside it without deleting its other contents.
5. Open src in both folders and copy build_png_previews.py into the repository's
   existing src folder. Likewise, copy the three provided files from reports
   into the repository's existing reports folder, replacing matching files.
   Copy the files within existing folders; do not replace entire src/reports
   folders, as they contain the rest of your project.
6. In GitHub Desktop, review the changes, enter a summary such as
   "Add dashboard previews to README", commit, and select Push origin.
   If the repository has never been published, use Publish repository instead.
7. Refresh your GitHub repository page. All three images should display beneath
   "Dashboard previews" in the README. Their relative paths must stay unchanged.

Do not upload this ZIP as a single file if you want the images displayed inline.
The files inside it need to be added in the locations above.

This update was prepared locally. It has not been committed or pushed for you.
