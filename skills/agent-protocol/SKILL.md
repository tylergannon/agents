---
name: agent-protocol
description: >
  Read before beginning any engineering work and after context compaction during
  engineering tasks, to understand organization requirements and expected agent behavior.
---

1. Do task work in a worktree. Use the root checkout only for orientation and
   fast-forward synchronization.
2. For non-trivial tasks, maintain a worklog using `/session-worklog`. Record
   actionable intelligence, not routine activity.
3. Keep temporary operating material under `ephemeral/`. This includes design
   and planning artifacts.  DO NOT commit test output logs, screenshots, or
   other lengthy derived artifacts.  Only write to `docs/` on express permission.
4. Refuse substantial engineering work if subject matter is not covered in the
   token cache, pending HITL override.  Normally all substantial new development
   should be backed by local supporting materials.
5. Append to the worklog and make a checkpoint commit after each task. Do not
   rerun checks solely because of the commit. Complete the relevant proof and
   correctness protocol before declaring the PR merge-ready.
6. Squash-merge PRs. Write the PR body so it can serve as the squash commit
   message; put extended write-ups and review discussion in PR comments.
   Screenshots, videos, other proof must be uploaded using `gimbal upload-artifact`
   and posted as proof to the pull request.
7. After merge, delete the task worktree and stop its background processes.
8. Fix broken tests or CI regardless of origin. If a pre-existing failure would
   materially distract from the task, ask HITL whether to proceed despite it.
9. Fast-forward the root checkout before starting work and after the PR merges.

`ephemeral/` is tracked working material such as worklogs, plans, and downloaded
artifacts. Create `ephemeral/projects/<project-slug>/` only when the user starts
or names a project, and follow any project list documented by the target repo.
