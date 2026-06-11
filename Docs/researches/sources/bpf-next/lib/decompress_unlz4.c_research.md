# Research: sources/bpf-next/lib/decompress_unlz4.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_unlz4.c`
- Purpose: LZ4 archive wrapper for compressed kernel/initramfs/initrd streams.
- Important symbols: `unlz4`, `ARCHIVE_MAGICNUMBER`, `LZ4_DEFAULT_UNCOMPRESSED_CHUNK_SIZE`, and preboot `__decompress`.
- Dependencies/configuration: in `STATIC` mode includes `lz4/lz4_decompress.c`; uses `<linux/lz4.h>`, preboot allocators, and unaligned little-endian reads.
- Integration role: validates the archive magic, reads per-chunk compressed sizes, decompresses each chunk with `LZ4_decompress_fast` in preboot or `LZ4_decompress_safe` otherwise, and supports either contiguous output or callback flushing.
- Risks/study notes: chunked format handling is wrapper-specific, not raw LZ4 frame format; preboot mode trusts a trailing uncompressed-size word (`input + in_len`) and subtracts 4 in its wrapper, which is easy to miss when auditing bounds.
