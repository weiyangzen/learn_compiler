# Research: sources/bpf-next/lib/decompress.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress.c`
- Purpose: detects compression format from the first two bytes and returns the corresponding decompressor entry point.
- Important symbols: `struct compress_format`, `compressed_formats[]`, and `decompress_method()`.
- Dependencies/configuration: compile-time `CONFIG_DECOMPRESS_*` toggles map unavailable decompressors to `NULL`; includes all decompressor headers plus generic decompression API.
- Integration role: central format probe for preboot/initramfs-style callers; also optionally returns the human-readable format name.
- Risks/study notes: detection is strictly 2-byte magic based and returns a function pointer that may be `NULL` if support was compiled out; gzip has two accepted magics here.
