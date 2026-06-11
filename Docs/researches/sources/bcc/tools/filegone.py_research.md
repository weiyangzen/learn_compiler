# Research: sources/bcc/tools/filegone.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/filegone.py`
Purpose: trace successful file deletion and rename events and report why a file “went away.”
Important symbols/config: `currdata` caches per-TID rename/unlink metadata until function return; runtime substitutes correct `vfs_rename`/`vfs_unlink` signatures for old/new kernels using BTF field checks on `renamedata`.
Dependencies/integration: kprobes on `vfs_unlink`, `vfs_rmdir`, `vfs_rename` plus corresponding kretprobes; user space maps action byte `'D'/'R'` to `DELETE/RENAME`.
Risks/study notes: failed operations are intentionally suppressed at return; only basenames are captured, not full paths; rename output is source basename to destination basename without directory context.
