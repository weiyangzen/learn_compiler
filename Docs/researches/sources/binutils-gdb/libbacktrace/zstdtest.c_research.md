# Research: sources/binutils-gdb/libbacktrace/zstdtest.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/zstdtest.c`
- Purpose: tests and benchmarks the internal Zstandard decompressor.
- Important symbols: `struct zstd_test`, `test_samples`, `test_large`, `average_time`.
- Key behavior: checks hand-coded compressed payloads with `backtrace_uncompress_zstd`; if `HAVE_ZSTD`, compresses a large file with libzstd, verifies decoding, and compares timing to `ZSTD_decompress`.
- Dependencies: optional `<zstd.h>`, `clock_gettime`, `SRCDIR`, internal decompressor API.
- Integration role: validates support for zstd-compressed debug sections or payloads handled by libbacktrace.
- Risks: fixed-size destination buffers mean callers must already know expected uncompressed size; performance numbers depend on platform clock source and optional corpus file.
- Study notes: unlike zlib/LZMA tests, the API here writes into caller-provided output rather than allocating it.
