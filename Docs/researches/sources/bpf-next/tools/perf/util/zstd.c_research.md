# Research: sources/bpf-next/tools/perf/util/zstd.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/perf/util/zstd.c`
Purpose: zstd stream wrapper for compressing perf data into record-sized chunks and decompressing stream data back into memory.

Important symbols/configuration: `zstd_init()` seeds `comp_level` and clears stream pointers; `zstd_fini()` frees `ZSTD_{D,C}Stream`; `zstd_compress_stream_to_records()` lazily creates a compression stream, repeatedly calls a caller-supplied `process_header(record, increment)` hook before and after each chunk, and flushes each chunk; `zstd_decompress_stream()` lazily creates a decompression stream and drains input until consumed.

Dependencies: zstd types/functions via `util/compress.h`; logging via `util/debug.h` and `pr_err()`.

Integration role: bridges zstd streaming with perf’s record-oriented storage format by letting the caller prepend/patch record headers around compressed payload fragments.

Risks/study notes: on compression error it falls back to `memcpy(dst, src, src_size)` and returns `src_size`, which preserves data but changes semantics from compressed to raw; there is little explicit capacity validation around `dst_size` after header growth; decompression returns partial output on error instead of a negative errno-style code.
