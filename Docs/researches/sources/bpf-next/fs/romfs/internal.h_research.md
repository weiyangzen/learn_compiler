# Research: sources/bpf-next/fs/romfs/internal.h

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/romfs/internal.h`
- Purpose: private RomFS declarations shared across implementation files.
- Important symbols: `struct romfs_inode_info` extends `inode` with metadata/data offsets; `romfs_maxsize()` treats `sb->s_fs_info` as the maximum filesystem size; `ROMFS_I()` is the typed accessor; `romfs_ro_fops` is switched to NOMMU-specific ops when applicable.
- Dependencies/config: depends on `<linux/romfs_fs.h>` and compile-time config around `CONFIG_MMU` and `CONFIG_ROMFS_ON_MTD`.
- Integration role: ties storage code, inode layout, and optional NOMMU file operations together.
- Risks: `romfs_maxsize()` assumes `s_fs_info` is already populated with a size-like value; consumers must respect that convention.
- Study notes: small but important header; the meaning of `i_metasize` and `i_dataoffset` explains how `mmap-nommu.c` computes physical mapping offsets.
