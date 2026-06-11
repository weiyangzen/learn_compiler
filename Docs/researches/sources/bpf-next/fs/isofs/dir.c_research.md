# Research: sources/bpf-next/fs/isofs/dir.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/dir.c`
Purpose: directory iteration and non-Rock-Ridge name translation helpers. Important symbols: `isofs_name_translate()`, `get_acorn_filename()`, `do_isofs_readdir()`, `isofs_readdir()`, `isofs_dir_operations`, `isofs_dir_inode_operations`. Dependencies/integration: consumes raw ISO directory records via `isofs_bread()`, consults superblock options (`rock`, `joliet`, `mapping`, `hide`, `showassoc`), and emits entries through VFS `dir_emit*`. Risks/study notes: split directory entries spanning buffers are manually reconstructed; inode numbers for readdir are normalized from the first directory entry in a multi-extent chain; malformed entry lengths return `-EIO`.
