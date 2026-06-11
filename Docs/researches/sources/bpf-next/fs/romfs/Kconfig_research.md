# Research: sources/bpf-next/fs/romfs/Kconfig

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/romfs/Kconfig`
- Purpose: build-time configuration for the RomFS filesystem and its supported backing stores.
- Important symbols/configuration: `ROMFS_FS` is the main tristate; a `choice` selects block-backed, MTD-backed, or both; derived bools `ROMFS_ON_BLOCK` and `ROMFS_ON_MTD` enable code paths and `ROMFS_ON_BLOCK` selects `BUFFER_HEAD`.
- Dependencies: top-level dependency is `BLOCK || MTD`; MTD support has module/built-in compatibility constraints (`MTD=y || (ROMFS_FS=m && MTD)`).
- Integration role: drives conditional compilation seen in `Makefile`, `internal.h`, `mmap-nommu.c`, and `storage.c`.
- Risks: configuration matrix matters. A bad combination would remove all backing-store implementations, hence the compile-time guard in `storage.c`.
- Study notes: `ROMFS_BACKED_BY_BOTH` is just UI; actual source selection uses the derived `ROMFS_ON_*` symbols.
