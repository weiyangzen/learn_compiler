# Research: sources/bpf-next/fs/cramfs/Kconfig

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/cramfs/Kconfig`
Purpose: declares CramFS support and its transport options. Key config is `CRAMFS` plus optional `CRAMFS_BLOCKDEV` and `CRAMFS_MTD`; it selects `ZLIB_INFLATE` and documents the filesystem’s intentional limits. Integration role: build-time feature gating for read-only compressed filesystem support over block devices and/or directly mapped flash.
