# Research: sources/bpf-next/fs/qnx6/namei.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/namei.c`
- Purpose: performs pathname lookup for QNX6.
- Important symbols: `qnx6_lookup()` and delegated search helper `qnx6_find_ino()`.
- Dependencies/config: depends on long-name limit `QNX6_LONG_NAME_MAX` and inode loader `qnx6_iget()`.
- Integration role: thin VFS lookup wrapper over the directory scanning logic in `dir.c`.
- Risks: names longer than `QNX6_LONG_NAME_MAX` are rejected immediately; all other lookup complexity is hidden in `qnx6_find_ino()`.
- Study notes: this file is intentionally small; most interesting lookup behavior lives in `dir.c`.
