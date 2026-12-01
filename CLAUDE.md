# Notes for Claude sessions on HH-Locations

CSS and JS that are pasted by hand into Stockist, the store locator on
hhbagels.com (homepage and `/contact`). Merging here deploys nothing: someone
has to paste the change into Stockist. The README records what's live.

- Keep changes small and scoped to the bug or the review comment.
- When you change the CSS or JS, update the matching README section in the
  same PR, and say in the PR what has to be pasted where.
- There's no build. CodeQL is the only CI.

## How PRs land

Claude Ship runs on this repo. Code Review reviews every push, PR Steward fixes
review findings and failing checks, and Claude Approvals (`.claude/approvals.yml`)
holds the merge until Code Review passes.

A PR is ready to merge only when all of these hold on its head commit:
- CI is green.
- The **Claude Approvals** check is green. It turns green once Code Review has
  no open Important finding, and Claude then approves the PR.
- PR Steward isn't mid-fix (no `claude-pr-steward-is-working` label).
- No Important (🔴) finding from `claude[bot]` is still open. Optional nits
  get a reply but don't hold the merge.

Once all of that holds, `.github/workflows/automerge.yml` squash-merges the PR
and deletes its branch. It only merges JD's own PRs (Claude sessions push as
JD), never forks. Add the `hold` label to keep a PR open.

Open PRs ready for review, not as drafts. Code Review, PR Steward and the
auto-merge all skip drafts, so a draft just sits.
`main` takes changes only through PRs that pass this gate.
