# Research: sources/bcc/tools/filetop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/filetop.py`
Purpose: top-style per-thread file I/O summary by file, with optional directory restriction and read-only/write-only modes.
Important symbols/config: BPF summary key `info_t` includes inode/dev/rdev/pid/name_len/comm/name/type; `DIRECTORY_FILTER` can be substituted with a parent-inode equality check from `-d`; user space sorts on selected metric and truncates long basenames.
Dependencies/integration: attaches to `vfs_read`/`vfs_write`; uses `os.lstat` to resolve directory inode and batch map ops when available.
Risks/study notes: directory filter checks only immediate parent inode, not recursive ancestry; key includes basename and inode metadata, so renamed files or inode reuse affect grouping; non-regular filtering is based on `i_mode` at event time.
