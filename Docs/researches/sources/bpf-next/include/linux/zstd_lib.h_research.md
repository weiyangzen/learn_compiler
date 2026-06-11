# Research: sources/bpf-next/include/linux/zstd_lib.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/linux/zstd_lib.h`
- Purpose: kernel-visible Zstandard API header. It exposes one-shot, context-based, streaming, dictionary, frame-inspection, memory-estimation, and experimental compression/decompression interfaces.
- Important symbols/config:
  `ZSTD_VERSION_*` = `1.5.7`; `ZSTD_MAGICNUMBER`, dictionary/skippable-frame magic values; `ZSTD_COMPRESSBOUND`, `ZSTD_MAX_INPUT_SIZE`; error helpers `ZSTD_isError()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorName()`.
  Core opaque types: `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`; stream aliases `ZSTD_CStream`, `ZSTD_DStream`; buffers `ZSTD_inBuffer`, `ZSTD_outBuffer`.
  Major enums: `ZSTD_strategy`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_ResetDirective`, `ZSTD_EndDirective`.
- Dependencies: `linux/types.h` for `size_t`, `linux/zstd_errors.h` for `ZSTD_ErrorCode`, and `linux/limits.h` for `INT_MAX` outside the static-only section.
- Integration role: this is the contract layer between callers and the zstd implementation. It also partitions “stable” APIs from `ZSTD_STATIC_LINKING_ONLY`/experimental APIs, including sequence-producer, frame-header parsing, static allocation, and low-level block/frame helpers.
- Risks:
  Sticky context parameters and dictionary state can persist across frames and surprise callers.
  Many deprecated APIs remain declared; mixing old and new entry points can reset or ignore advanced parameters.
  Experimental enum values are explicitly unstable.
  Frame metadata helpers warn that sizes from untrusted input must be bounded by the caller.
  Multi-threaded parameters are conditional on build support and may error/no-op otherwise.
- Study notes: the header is effectively two APIs in one file: stable API up to the first `#endif`, then static-only/experimental extensions. Several abstractions are aliases (`ZSTD_CStream == ZSTD_CCtx`, `ZSTD_DStream == ZSTD_DCtx`), so behavioral differences are API-level, not type-level.
