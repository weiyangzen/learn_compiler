# Research: sources/bcc/tools/fileslower.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/fileslower.py`
Purpose: trace slow synchronous VFS reads/writes across filesystems, optionally restricted to regular files and/or one TGID.
Important symbols/config: `entryinfo` keyed by TID stores size, timestamp, basename, and comm; entry probes reject async I/O by requiring `read_iter`/`write_iter`; `MIN_US`, `TGID_FILTER`, and `TYPE_FILTER` are injected.
Dependencies/integration: prefers `__vfs_read/__vfs_write` with fallback to `vfs_read/vfs_write`; no filesystem-specific filtering, so it sits above fs-specific tools in the stack.
Risks/study notes: basename capture truncates to `DNAME_INLINE_LEN`; only synchronous VFS paths are observed, so AIO and many other operations are absent; overhead can be high because probes sit on very hot generic paths.
