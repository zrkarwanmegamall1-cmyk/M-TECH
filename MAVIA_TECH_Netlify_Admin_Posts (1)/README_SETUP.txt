M TECH — NETLIFY POSTS + ADMIN PANEL

This version is prepared for Netlify + GitHub + Decap CMS.

IMPORTANT:
Your current Netlify drag-and-drop deployment is static. For the Admin > Posts "Publish" button to actually save posts, the site must be connected to a GitHub repository. Decap CMS writes the post data to content/posts.json and Netlify republishes the site.

SETUP:
1. Create a GitHub repository named: maviatech
2. Upload ALL files/folders from this package to that repository, keeping:
   - index.html
   - admin/index.html
   - admin/config.yml
   - content/posts.json
   - uploads/
3. Open admin/config.yml and replace:
   YOUR_GITHUB_USERNAME/maviatech
   with your real GitHub username/repository.
4. In Netlify, connect this site to that GitHub repository and deploy from branch main.
5. Open:
   https://YOUR-SITE.netlify.app/admin/
6. Log in with a GitHub account that has write access to the repository.
7. Click Posts -> edit/add a post -> Publish.
8. Netlify will redeploy, and the post will appear in the Posts section on the homepage.

CLIENT ACCESS:
Clients do NOT need a Netlify or GitHub account to view the website. Only the person managing posts needs CMS/GitHub access.

NOTE:
This package uses Decap CMS with the GitHub backend. It avoids Netlify's deprecated Git Gateway setup.
