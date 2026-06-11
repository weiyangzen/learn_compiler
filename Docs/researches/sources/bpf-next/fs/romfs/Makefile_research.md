# Research: sources/bpf-next/fs/romfs/Makefile

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/romfs/Makefile`
- Purpose: defines the RomFS object list and conditional NOMMU/MMTD build composition.
- Important symbols/configuration: `obj-$(CONFIG_ROMFS_FS) += romfs.o`; core objects are `storage.o` and `super.o`; `mmap-nommu.o` is added only when `CONFIG_MMU != y` and `CONFIG_ROMFS_ON_MTD` is enabled.
- Dependencies: directly mirrors the Kconfig-derived symbols, especially the backing-store choice and MMU state.
- Integration role: minimal build glue that determines whether direct MTD NOMMU mmap support is linked into the filesystem module/object.
- Risks: none in logic beyond ensuring Kconfig and source `#ifdef`s stay aligned.
- Study notes: useful for understanding why `romfs_ro_fops` is conditionally defined in `internal.h`.
