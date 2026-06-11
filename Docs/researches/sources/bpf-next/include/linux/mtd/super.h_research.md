# Research: sources/bpf-next/include/linux/mtd/super.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/super.h`
- Purpose: helpers for mounting filesystems directly on MTD devices.
- Key symbols: `get_tree_mtd()` and `kill_mtd_super()`.
- Dependencies/integration: only available in-kernel; bridges `fs_context`/superblock logic with MTD-backed filesystems. Risk/study notes: tiny surface, but important because it is the filesystem-facing entry point rather than a flash-driver interface.
