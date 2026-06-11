# Research: sources/bpf-next/fs/romfs/mmap-nommu.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/romfs/mmap-nommu.c`
- Purpose: provides read-only NOMMU mmap support for RomFS when backed by MTD.
- Important symbols: `romfs_get_unmapped_area()` validates mapping bounds and forwards to `mtd_get_unmapped_area()` using inode `i_dataoffset`; `romfs_mmap_prepare()` only permits shared mappings; `romfs_mmap_capabilities()` exposes MTD mmap capabilities; `romfs_ro_fops` installs these hooks.
- Dependencies/config: only relevant for `!CONFIG_MMU && CONFIG_ROMFS_ON_MTD`; depends on `mtd/super.h` and inode metadata from `ROMFS_I()`.
- Integration role: replaces generic read-only file ops so NOMMU systems can map RomFS file data directly from addressable MTD storage.
- Risks: bounds validation is careful but easy to get wrong; only shared mappings are allowed; absence of `s_mtd` degrades to `-ENOSYS`/copy mappings.
- Study notes: mapping offset is file-page offset plus filesystem data offset, not inode metadata offset. This file is narrowly scoped and build-gated.
