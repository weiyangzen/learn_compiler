# Research: sources/bpf-next/tools/perf/util/compress.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/compress.h`
- Purpose: compile-time abstraction for gzip, lzma, and zstd compression/decompression helpers.
- Important symbols/config: gzip/lzma detection APIs; `struct zstd_data`; zstd stream init/fini/compress/decompress entry points; stub fallbacks when features are not built.
- Dependencies: optional `zstd.h`, feature macros `HAVE_ZSTD_SUPPORT`, `HAVE_ZLIB_SUPPORT`, `HAVE_LZMA_SUPPORT`.
- Integration role: shared compression interface for perf data file handling and streamed record compression.
- Risks: stub implementations often return `0` or `false`, so callers must distinguish “unsupported” from “success with empty result”; the `process_header` callback in zstd compression is ABI-significant for record framing.
- Study notes: only declarations are visible here; actual compression semantics depend on out-of-scope implementation files.
