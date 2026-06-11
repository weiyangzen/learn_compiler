# Research: sources/bpf-next/include/linux/fiemap.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fiemap.h`
- Purpose: kernel-side fiemap request context and helper prototypes for filesystem extent mapping.
- Important symbols: `struct fiemap_extent_info`, `fiemap_prep()`, `fiemap_fill_next_extent()`.
- Dependencies/integration: builds on UAPI `<uapi/linux/fiemap.h>` and VFS inode types from `<linux/fs.h>`; used by filesystems implementing `FIEMAP`.
- Risks/study notes: `fi_extents_start` is a userspace pointer, so implementations must use the helpers instead of open-coding copies. `fiemap_prep()` is the flag-validation/generic-prep entry point to look up in implementations.
