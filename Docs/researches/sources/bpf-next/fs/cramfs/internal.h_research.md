# Research: sources/bpf-next/fs/cramfs/internal.h

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/cramfs/internal.h`
Purpose: declares the decompression interface used by CramFS VFS code. Important symbols: `cramfs_uncompress_block()`, `cramfs_uncompress_init()`, `cramfs_uncompress_exit()`. Integration role: narrow boundary between filesystem logic and zlib wrapper.
