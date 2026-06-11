# Research: sources/bpf-next/fs/zonefs/Kconfig

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/zonefs/Kconfig`
- Purpose: build-time enablement for the `zonefs` filesystem.
- Important symbols/configuration: `config ZONEFS_FS`, `depends on BLOCK`, `depends on BLK_DEV_ZONED`, `select FS_IOMAP`, `select CRC32`.
- Dependencies/config: requires zoned block-device support and iomap infrastructure; CRC32 is needed for on-disk superblock checksum validation.
- Integration role: exposes zonefs as a tristate module/subsystem.
- Risks: none in code terms; dependency selection indicates hard reliance on zoned block semantics.
- Study notes: the minimal dependency set explains why zonefs code is iomap-centric and block-device focused.
