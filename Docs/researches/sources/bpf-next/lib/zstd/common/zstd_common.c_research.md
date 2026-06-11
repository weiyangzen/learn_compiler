# Research: sources/bpf-next/lib/zstd/common/zstd_common.c

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/zstd_common.c`
- Purpose: exports the stable zstd version and error-management functions.
- Important symbols/configuration: `ZSTD_versionNumber()`, `ZSTD_versionString()`, `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()`.
- Dependencies: `error_private.h`, `zstd_internal.h`, and `ZSTD_DEPS_NEED_MALLOC` to shape dependency shims.
- Integration role: thin external-facing wrapper layer mapping public zstd API calls to internal error/version macros and helpers.
- Risks: minimal logic here; correctness depends almost entirely on definitions coming from included headers. The `#undef ZSTD_isError` step matters because `zstd_internal.h` maps it to an inline macro and this TU must export a symbol.
- Study notes: this file is the canonical bridge from macro/inlined internals to externally linkable public functions.
