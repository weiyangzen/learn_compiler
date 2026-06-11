# Research: sources/bpf-next/fs/cramfs/uncompress.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/cramfs/uncompress.c`
Purpose: wraps zlib inflate for CramFS data blocks. Important symbols: global `z_stream stream`, `initialized` refcount, `cramfs_uncompress_block()`, and init/exit allocation of `stream.workspace`. Dependencies are `linux/zlib.h` and vmalloc’d workspace memory. Integration role: shared decompressor backend for all mounted CramFS instances; clear risk/study note is explicit single-threaded global state, which is why the VFS side serializes reads with `read_mutex`.
