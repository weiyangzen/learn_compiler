# Research: sources/bpf-next/fs/exfat/file.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/file.c`
- Purpose: regular-file VFS operations: resize, `fallocate`, setattr/getattr, ioctls, read/write iterators, mmap setup, fsync, and FITRIM/label/shutdown ioctls.
- Important symbols: `exfat_cont_expand()` grows cluster allocation without zeroing valid-data gaps; `__exfat_truncate()` truncates allocation and writes inode metadata in safe order; `exfat_setattr()` integrates VFS attribute changes with exFAT-specific mode and truncation rules; `exfat_file_write_iter()` and `exfat_page_mkwrite()` extend `valid_size`; `exfat_ioctl()` dispatches FAT/exFAT-specific controls.
- Dependencies: VFS generic helpers, `inode.c`/`fatent.c` truncation and allocation, `nls.c` for volume-label conversion, `balloc.c` for trim, and shutdown support declared in the header.
- Integration role: user-facing file semantics layer above the exFAT block mapper and directory-entry persistence logic.
- Risks/study notes: exFAT distinguishes `i_size` from `valid_size`; many paths exist solely to zero unwritten gaps before exposing data. The code treats sparse-like holes carefully even though exFAT is extent/FAT based. Forced-shutdown checks short-circuit most entry points.
