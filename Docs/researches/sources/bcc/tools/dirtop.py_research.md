# Research: sources/bcc/tools/dirtop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/dirtop.py`
Purpose: interval top-style directory I/O summary, aggregating reads/writes and bytes for matched root directories.
Important symbols/config: BPF `counts` keyed by directory inode ID; Python expands globs from `--root-directories`, substitutes inode array `DIRECTORY_INODES` and `INODES_NUMBER`, and walks up parent dentries in BPF up to 50 levels to find a tracked ancestor.
Dependencies/integration: attaches to `vfs_read`/`vfs_write`; uses `glob`, `os.lstat`, and `stat.ST_INO` to precompute tracked directory inodes; batch hash ops are used when supported.
Risks/study notes: hard limit of 15 directories is enforced to keep BPF program/verifier manageable; inode-only matching ignores mount/device context and can alias; parent walk depth is fixed and may miss deeply nested matches.
