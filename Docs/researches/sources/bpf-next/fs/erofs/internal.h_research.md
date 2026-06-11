# Research: sources/bpf-next/fs/erofs/internal.h

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/internal.h`
- Purpose: central internal API and in-memory structure definitions for EROFS.
- Important symbols: `struct erofs_sb_info`, `struct erofs_inode`, `struct erofs_map_blocks`, `struct erofs_map_dev`, feature-test helpers `erofs_sb_has_*`, address-space selector `erofs_get_aops()`, and many exported helper prototypes.
- Dependencies/integration: every EROFS C file includes this. It defines the compile-time feature seams for ZIP, file-backed mode, fscache, and page-cache share.
- Risks: many behaviors are hidden behind config-dependent inline stubs, so reading call sites without checking config can mislead. `erofs_inode` uses unions heavily; field meaning changes by datalayout.
- Study notes: this is the runtime counterpart to `erofs_fs.h`. Study `erofs_sb_info` to understand mount-global state: devices, compression config, xattrs, sysfs, fscache, and page-cache sharing.
