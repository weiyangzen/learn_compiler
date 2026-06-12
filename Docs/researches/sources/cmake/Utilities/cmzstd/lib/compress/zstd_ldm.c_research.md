# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_ldm.c

## Purpose
Implements long distance matching (LDM) support: rolling split detection, long-range hash-table population, generation of raw long-distance sequences, and integration of those sequences into normal block compression.

## Important APIs/Data Structures
- Rolling-hash internals:
  `ldmRollingHashState_t`, `ZSTD_ldm_gear_init()`, `ZSTD_ldm_gear_reset()`, and `ZSTD_ldm_gear_feed()`.
- Parameter and capacity APIs:
  `ZSTD_ldm_adjustParameters()`, `ZSTD_ldm_getTableSize()`, and `ZSTD_ldm_getMaxNbSeq()`.
- Table operations:
  `ZSTD_ldm_getBucket()`, `ZSTD_ldm_insertEntry()`, `ZSTD_ldm_fillHashTable()`, and `ZSTD_ldm_reduceTable()`.
- Sequence generation:
  `ZSTD_ldm_generateSequences_internal()` and public `ZSTD_ldm_generateSequences()`.
- Sequence consumption:
  `ZSTD_ldm_skipSequences()`, `ZSTD_ldm_skipRawSeqStoreBytes()`, `maybeSplitSequence()`, and `ZSTD_ldm_blockCompress()`.
- Main data structures are `ldmState_t`, `ldmParams_t`, `ldmEntry_t`, `ldmMatchCandidate_t`, `RawSeqStore_t`, and normal compression-side `ZSTD_MatchState_t` / `SeqStore_t`.

## Control Flow
- `ZSTD_ldm_adjustParameters()` derives defaults from normal compression parameters: window log is inherited, hash rate and hash log are inferred, minimum match length is chosen, and bucket size is bounded by hash size.
- `ZSTD_ldm_fillHashTable()` runs the gear hash over input, records split points, hashes `minMatchLength`-sized anchors with `XXH64`, and inserts compact `(offset, checksum)` entries into LDM buckets.
- `ZSTD_ldm_generateSequences_internal()` scans split candidates, compares them against bucket entries, measures forward and backward extension, and emits `rawSeq` entries when a long match survives overlap checks and minimum-match rules.
- Public `ZSTD_ldm_generateSequences()` chunks large input to enforce max-distance constraints, performs overflow correction, updates the window, and merges leftover literals across chunk boundaries.
- `ZSTD_ldm_blockCompress()` either:
  hands the raw sequence store to the optimal parser (`strategy >= ZSTD_btopt`) so LDM acts as extra candidates, or
  iterates through raw LDM sequences, compresses intervening literals with the normal block compressor, stores the long-distance matches explicitly, and then compresses trailing literals.
- Skipping helpers adjust `RawSeqStore_t` position when bytes are consumed outside `ZSTD_ldm_blockCompress()`, including block splits and partial-sequence carryover.

## Dependencies
- Direct includes: `zstd_ldm.h`, `../common/debug.h`, `../common/xxhash.h`, `zstd_fast.h`, `zstd_double_fast.h`, and `zstd_ldm_geartab.h`.
- Depends on normal-window helpers and sequence machinery from `zstd_compress_internal.h`, including overflow correction, max-distance enforcement, `ZSTD_selectBlockCompressor()`, `ZSTD_storeSeq()`, and raw sequence store definitions.
- Uses fast/double-fast table fillers so the block compressor’s normal match state stays coherent around LDM-produced sequences.

## Integration Points
- Sits between high-level frame/block management and ordinary block compressors.
- Produces `RawSeqStore_t` data consumed either directly by `ZSTD_ldm_blockCompress()` or indirectly by the optimal parser via `ms->ldmSeqStore`.
- Reuses ordinary block compressors selected from the main strategy configuration, so LDM is an augmentation layer rather than a separate full compressor.
- The ext-dictionary-aware matching helpers align with the same dictionary/prefix segmentation rules used in lazy and optimal parsing.

## Risks
- The rolling split heuristic is probabilistic; poor parameter tuning can overproduce or underproduce candidates, affecting both ratio and CPU.
- Sequence generation must handle overlap, chunking, and overflow correction carefully; mistakes would create invalid offsets or mismatched literal accounting across blocks.
- `maybeSplitSequence()` and the skip helpers can shorten matches below `minMatch`; callers must rely on the existing rejection paths to avoid emitting illegal sequences.
- LDM is tightly coupled to max-distance enforcement and dictionary invalidation on overflow correction, so stale window state is a significant correctness risk.

## Test/Build Signals
- `assert()` and `DEBUGLOG()` guard many invariants around chunking, workspace sizing, max distances, and store bounds.
- `ZSTD_ldm_generateSequences()` returns `ERROR(dstSize_tooSmall)` when raw sequence capacity is exhausted; tests should exercise that boundary.
- Strategy-dependent branches in `ZSTD_ldm_fillFastTables()` mean build/test coverage should include `fast`, `dfast`, and non-fast strategies, plus both optimal-parser and non-optimal-parser LDM consumption paths.
