# Research: sources/bpf-next/lib/zstd/compress/zstd_ldm.c

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_ldm.c`
Purpose: implements long-distance matching (LDM): detect far matches with a rolling gear hash + xxHash table, materialize them as raw sequences, then integrate them with normal block compression.

Important symbols/configuration:
- Constants: `LDM_BUCKET_SIZE_LOG`, `LDM_MIN_MATCH_LENGTH`, `LDM_HASH_RLOG`.
- Rolling hash state (`ldmRollingHashState_t`) and helpers `ZSTD_ldm_gear_init/reset/feed()` use `ZSTD_ldm_gearTab`.
- Parameter normalization is centralized in `ZSTD_ldm_adjustParameters()`.
- Table sizing helpers: `ZSTD_ldm_getTableSize()`, `ZSTD_ldm_getMaxNbSeq()`.
- Core generation path: `ZSTD_ldm_generateSequences_internal()` scans split points, checks candidate buckets, extends matches forward/backward, and emits `rawSeq`.
- Consumption path: `ZSTD_ldm_blockCompress()` interleaves precomputed LDM sequences with the normal selected block compressor.

Dependencies/integration:
- Uses `xxh64()` from `<linux/xxhash.h>`.
- Reuses fast/double-fast table-fill helpers before compressing literal gaps.
- Depends on window overflow correction (`ZSTD_window_*`), raw sequence storage, and `ZSTD_selectBlockCompressor()`.
- For high strategies (`>= ZSTD_btopt`), LDM sequences are only candidate hints via `ms->ldmSeqStore`; lower strategies force them into output.

Risks:
- Correctness depends on maintaining valid offsets across window enforcement, overflow correction, extDict boundaries, and block splitting.
- `rawSeqStore` capacity exhaustion returns an error during generation; callers need enough space from `ZSTD_ldm_getMaxNbSeq()`.
- Match skipping optimization for repeated patterns intentionally avoids inserting all overlapping repeats; a bug there would hurt either speed badly or miss valid anchors.
- Two different skip APIs (`ZSTD_ldm_skipSequences()` vs `ZSTD_ldm_skipRawSeqStoreBytes()`) are explicitly not interchangeable.

Study notes:
- The code has two phases: offline match discovery, then normal compressor orchestration around those matches.
- `maybeSplitSequence()` is the key adapter between arbitrary-length LDM matches and fixed-size blocks.
- LDM here is not a standalone compressor; it is a preprocessor / auxiliary match source.
