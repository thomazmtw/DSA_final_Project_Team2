# Team contribution guide

## Assigned work

Pick up the GitHub issue assigned to you and coordinate with its epic issue.

### Sprint 1 — Dataset and Abstract Submission (9–11 Dec 2026)
| Issue | Task | Owner |
|---|---|---|
| [#5](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/5) | Collect the project dataset | @Sreejithjayachandran |
| [#10](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/10) | Verify dataset source, quality, and metadata | @aryas-droid |
| [#7](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/7) | Draft the project abstract | @Aish-leksh |
| [#8](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/8) | Finalize the dataset and abstract submission package | @thomazmtw |

### Sprint 2 — Data Understanding, EDA, and Preprocessing (11–16 Dec 2026)
| Issue | Task | Owner |
|---|---|---|
| [#3](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/3) | Inspect dataset schema, labels, and traffic classes | @thomazmtw |
| [#6](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/6) | Analyze class balance and key feature distributions | @Aish-leksh |
| [#4](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/4) | Clean data and prepare the preprocessing pipeline | @Sreejithjayachandran |
| [#9](https://github.com/thomazmtw/DSA_final_Project_Team2/issues/9) | Validate preprocessing output and document reproducibility | @aryas-droid |

## Branch and pull request workflow

Use the shared repository. Each contribution should go through a pull request into `main`; do not commit directly to `main`.

1. Open the issue assigned to you and confirm its acceptance criteria.
2. Update your local `main` branch:
   ```sh
   git checkout main
   git pull origin main
   ```
3. Create a short branch for the issue, for example:
   ```sh
   git checkout -b feature/issue-5-collect-dataset
   ```
   Use the pattern `feature/issue-<number>-<short-name>` for project work and `docs/<short-name>` for documentation.
4. Make your changes, then commit with a clear message:
   ```sh
   git add <changed-files>
   git commit -m "Complete issue #5 dataset collection"
   git push -u origin feature/issue-5-collect-dataset
   ```
5. On GitHub, open a pull request from your branch into `main`. In the description, link the issue with `Closes #5`, summarize the changes, and note how you checked them.
6. Ask one teammate to review the pull request. Address feedback, then merge after approval.

For another task, create a new branch from the latest `main`. Keep each pull request focused on one issue.
