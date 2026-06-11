# Research: sources/bpf-next/fs/cramfs/Makefile

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/cramfs/Makefile`
Purpose: defines the CramFS build. `cramfs.o` is composed from `inode.o` and `uncompress.o` when `CONFIG_CRAMFS` is enabled. Integration role: shows the split between VFS/format logic and zlib decompression support.
