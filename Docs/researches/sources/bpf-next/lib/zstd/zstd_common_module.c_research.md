# Research: sources/bpf-next/lib/zstd/zstd_common_module.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/zstd_common_module.c`
- Purpose: kernel module exporting zstd/common primitives used by both compression and decompression modules.
- Important symbols: exports `FSE_readNCount`, `HUF_readStats`, `HUF_readStats_wksp`, `ZSTD_isError`, `ZSTD_getErrorName`, and `ZSTD_getErrorCode`.
- Dependencies: includes kernel module infrastructure and common zstd headers; explicitly `#undef ZSTD_isError` before export because it is defined as a macro in `zstd_internal.h`.
- Integration role: shared symbol provider so compressor/decompressor modules can depend on one common module for table parsing and error reporting.
- Risks: macro/function duality around `ZSTD_isError` is easy to miss; exporting the wrong form would break linkage.
- Study notes: this is mostly module-plumbing, but it documents which low-level zstd helpers are considered cross-module ABI.
