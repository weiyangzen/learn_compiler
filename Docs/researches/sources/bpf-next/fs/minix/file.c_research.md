# Research: sources/bpf-next/fs/minix/file.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/minix/file.c`
- Purpose: regular-file operations and inode attribute updates for Minix FS.
- Important symbols/config: `minix_fsync()` delegates to `mmb_fsync()` over `minix_i(...)->i_metadata_bhs`; `minix_file_operations` wires standard generic read/write/mmap/splice behavior; `minix_setattr()` validates size changes, updates page cache size with `truncate_setsize()`, calls `minix_truncate()`, then copies inode attributes and marks dirty. `minix_file_inode_operations` exports `.setattr` and `.getattr`.
- Dependencies/integration: depends on generic VFS helpers and Minix inode-private metadata. This file is the regular-file counterpart to the directory logic in `dir.c`.
- Risks: truncation path must keep on-disk block mapping and page cache consistent; `setattr_prepare()` and `inode_newsize_ok()` gate correctness, so any Minix-specific invariants must be enforced through those or `minix_truncate()`, which is outside the visible subset.
- Study notes: this file is intentionally thin; most Minix file semantics are delegated to generic helpers or to non-visible code such as `minix_truncate()`.
