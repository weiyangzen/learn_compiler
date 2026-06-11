# Research: sources/bpf-next/lib/zstd/compress/zstd_lazy.h

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_lazy.h`
Purpose: public interface for the lazy-family compressors and helper hooks used by dictionary loading / table maintenance.

Important symbols/configuration:
- `ZSTD_LAZY_DDSS_BUCKET_LOG` defines dedicated-dictionary bucket fanout.
- `ZSTD_ROW_HASH_TAG_BITS` configures row-hash tag width.
- Declares helper entry points `ZSTD_insertAndFindFirstIndex()`, `ZSTD_row_update()`, `ZSTD_dedicatedDictSearch_lazy_loadDictionary()`, and `ZSTD_preserveUnsortedMark()`.

Dependencies/integration:
- Includes `zstd_compress_internal.h` for `ZSTD_MatchState_t`, `SeqStore_t`, `U32`, and repcode constants.
- Provides strategy-specific block compressor prototypes and macro aliases like `ZSTD_COMPRESSBLOCK_LAZY_ROW`.
- Build exclusions map unavailable compressors to `NULL`, so higher-level selector code can compile conditionally.

Risks:
- The header is almost entirely build-matrix plumbing; mismatched `#ifdef` expectations between callers and definitions would surface as null dispatch or missing entry points.
- `ZSTD_preserveUnsortedMark()` is declared here but implemented elsewhere; understanding binary-tree index reduction requires tracing that external definition.

Study notes:
- Useful as the strategy catalog for lazy-family modes.
- The macro aliases show the intended external API more clearly than the C file.
