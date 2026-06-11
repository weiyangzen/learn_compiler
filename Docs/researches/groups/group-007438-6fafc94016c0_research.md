## `sources/mold/third-party/zstd/lib/compress/zstd_lazy.c`
- Purpose: Implements Zstd’s greedy/lazy-family block compressors and their match finders: hash-chain, binary-tree, dedicated-dictionary search (DDS), and SIMD-friendly row-hash search.
- Important symbols/config:
  - `kLazySkippingStep`: enables sparse table updates after long incompressible runs.
  - Binary-tree path: `ZSTD_updateDUBT()`, `ZSTD_insertDUBT1()`, `ZSTD_DUBT_findBestMatch()`, `ZSTD_BtFindBestMatch()`.
  - Hash-chain path: `ZSTD_insertAndFindFirstIndex_internal()`, `ZSTD_HcFindBestMatch()`.
  - Row-hash path: `ZSTD_row_*` helpers, SIMD masks via SSE2/NEON/SWAR, `ZSTD_RowFindBestMatch()`.
  - DDS path: `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` and `ZSTD_dedicatedDictSearch_lazy_search()`.
  - Unified dispatch: `ZSTD_searchMax()` plus generated specializations over `(dictMode, mls, rowLog, searchMethod)`.
  - Parsing loops: `ZSTD_compressBlock_lazy_generic()` and `ZSTD_compressBlock_lazy_extDict_generic()`, wrapped by exported `greedy`, `lazy`, `lazy2`, `btlazy2` variants.
- Dependencies: Relies heavily on `ZSTD_MatchState_t`, window/dictionary fields, `ZSTD_hashPtr*`, `ZSTD_count*`, `MEM_read32`, repcode macros, `SeqStore_t`, and compile-time exclusions like `ZSTD_EXCLUDE_*`.
- Integration role: This is the core non-optimal parser for most mid-level compression strategies. It sits between low-level match-state maintenance and sequence emission via `ZSTD_storeSeq()`.
- Risks:
  - Many pointer/index invariants are only protected by asserts; correctness depends on maintained window boundaries and `iend-8` preconditions.
  - Complex mode interactions (`noDict`, `extDict`, `dictMatchState`, `dedicatedDictSearch`) make regressions easy.
  - Macro-generated specialization and manual branch shaping favor speed but complicate debugging and coverage.
  - SIMD row-hash logic depends on endianness/alignment assumptions and carefully rotated tag masks.
- Study notes: Read in layers: first `ZSTD_compressBlock_lazy_generic()`, then `ZSTD_searchMax()`, then one matchfinder backend at a time. Compare how repcode probing happens before full searches and how `ms->nextToUpdate` is advanced aggressively to skip repetitive regions.

## `sources/mold/third-party/zstd/lib/compress/zstd_lazy.h`
- Purpose: Public internal header for the lazy/greedy compressor family.
- Important symbols/config:
  - `ZSTD_LAZY_DDSS_BUCKET_LOG`: DDS bucket expansion factor.
  - `ZSTD_ROW_HASH_TAG_BITS`: row-hash tag width.
  - Declares helpers for table maintenance: `ZSTD_insertAndFindFirstIndex()`, `ZSTD_row_update()`, `ZSTD_dedicatedDictSearch_lazy_loadDictionary()`, `ZSTD_preserveUnsortedMark()`.
  - Declares all block-compressor entry points for greedy/lazy/lazy2/btlazy2 across no-dict, extDict, dictMatchState, DDS, and row-hash variants.
  - Maps unavailable strategies to `NULL` via `ZSTD_COMPRESSBLOCK_*` macros when excluded at build time.
- Dependencies: Includes `zstd_compress_internal.h`; consumers depend on these declarations to populate strategy dispatch tables.
- Integration role: Defines the contract between strategy selection code and the lazy-family implementations in `zstd_lazy.c`.
- Risks:
  - Large surface area of mode-specific entry points means macro mismatches or exclusion-guard mistakes can silently break strategy dispatch.
  - `NULL` macro aliases require callers to honor build-configuration constraints.
- Study notes: Use this file as an index of supported lazy-family variants; then map each declared function to the generic backend in `zstd_lazy.c`.

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm.c`
- Purpose: Implements long-distance matching (LDM): rolling-gear split detection, long-match hash tables, raw sequence generation, and block compression that interleaves LDM sequences with ordinary block compressors.
- Important symbols/config:
  - Core constants: `LDM_BUCKET_SIZE_LOG`, `LDM_MIN_MATCH_LENGTH`, `LDM_HASH_RLOG`.
  - Rolling hash state: `ldmRollingHashState_t`, `ZSTD_ldm_gear_init/reset/feed()`.
  - Parameter normalization: `ZSTD_ldm_adjustParameters()`.
  - Table sizing and capacity: `ZSTD_ldm_getTableSize()`, `ZSTD_ldm_getMaxNbSeq()`.
  - Hash table maintenance: `ZSTD_ldm_getBucket()`, `ZSTD_ldm_insertEntry()`, `ZSTD_ldm_fillHashTable()`, `ZSTD_ldm_reduceTable()`.
  - Match generation: `ZSTD_ldm_generateSequences_internal()` and chunked wrapper `ZSTD_ldm_generateSequences()`.
  - Sequence consumption: `ZSTD_ldm_skipSequences()`, `ZSTD_ldm_skipRawSeqStoreBytes()`, `maybeSplitSequence()`.
  - Compression integration: `ZSTD_ldm_blockCompress()`.
- Dependencies:
  - Uses `xxhash` for split fingerprints, `zstd_fast` / `zstd_double_fast` for pre-filling fast tables, and window helpers like `ZSTD_window_correctOverflow()` / `ZSTD_window_enforceMaxDist()`.
  - Operates on `ldmState_t`, `RawSeqStore_t`, `SeqStore_t`, `ZSTD_MatchState_t`, and `ZSTD_selectBlockCompressor()`.
- Integration role: Supplies optional precomputed long-range matches that either become mandatory sequences for non-optimal parsers or candidate matches for optimal parsers (`ms->ldmSeqStore` path).
- Risks:
  - Offset validity is subtle across chunking, extDict, and overflow correction; mistakes would yield invalid back-references.
  - `rawSeqStore` mutation (`pos`, `posInSequence`, sequence splitting) is stateful and easy to misuse across callers.
  - Performance/correctness hinge on carefully skipping overlapping repetitive matches after long runs.
- Study notes: Start with `ZSTD_ldm_blockCompress()` to see how LDM plugs into normal compression, then trace backward into sequence generation. The main mental split is “generate raw long matches” vs. “consume them while still letting normal matchfinders compress literals”.

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm.h`
- Purpose: Internal API for long-distance matching.
- Important symbols/config:
  - `ZSTD_LDM_DEFAULT_WINDOW_LOG`.
  - Declares table filling, sequence generation, block compression, skipping helpers, sizing helpers, and parameter adjustment.
  - Documents key usage constraints: caller must update the window first; sequence storage must be large enough; `ZSTD_ldm_blockCompress()` does not error.
- Dependencies: Includes `zstd_compress_internal.h` for LDM structs/types and `../zstd.h` for public CCtx-facing types.
- Integration role: Boundary between LDM implementation and the rest of the compressor pipeline.
- Risks:
  - API contracts are stateful and easy to violate, especially mixing `ZSTD_ldm_skipSequences()` and `ZSTD_ldm_skipRawSeqStoreBytes()`.
  - Header comment says `Ensures that the minMatchLength >= targetLength during optimal parsing`, but that enforcement is not visible here; worth validating in other code.
- Study notes: Treat this as the authoritative contract for sequencing LDM operations around block processing.

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm_geartab.h`
- Purpose: Provides the 256-entry constant gear-hash lookup table used by LDM rolling split detection.
- Important symbols/config:
  - `ZSTD_ldm_gearTab[256]`: `U64` table marked `UNUSED_ATTR`.
- Dependencies: Includes compiler/memory headers for `UNUSED_ATTR` and `U64`.
- Integration role: Pure data dependency for `ZSTD_ldm_gear_reset()` / `ZSTD_ldm_gear_feed()` in `zstd_ldm.c`.
- Risks:
  - Table quality directly affects split-point distribution; any accidental change alters LDM behavior globally.
  - Header-defined `static` table duplicates per translation unit including it, though here it is intended for internal use.
- Study notes: No logic here; only relevant when validating rolling-hash determinism or reproducing split decisions.

## `sources/mold/third-party/zstd/lib/compress/zstd_opt.c`
- Purpose: Implements binary-tree-backed optimal parsing (`btopt`, `btultra`, `btultra2`), including adaptive symbol pricing, full match enumeration, optional LDM candidate injection, and shortest-path sequence selection.
- Important symbols/config:
  - Pricing constants: `ZSTD_LITFREQ_ADD`, `ZSTD_MAX_PRICE`, `ZSTD_PREDEF_THRESHOLD`, `BITCOST_*`.
  - Price/stat functions: `ZSTD_bitWeight()`, `ZSTD_fracWeight()`, `ZSTD_rescaleFreqs()`, `ZSTD_rawLiteralsCost()`, `ZSTD_litLengthPrice()`, `ZSTD_getMatchPrice()`, `ZSTD_updateStats()`.
  - Tree maintenance and match enumeration: `ZSTD_insertBt1()`, `ZSTD_updateTree_internal()`, `ZSTD_insertBtAndGetAllMatches()`, generated `ZSTD_btGetAllMatches_*()`, `ZSTD_selectBtGetAllMatches()`.
  - 3-byte side hash: `ZSTD_insertAndFindFirstIndexHash3()`.
  - LDM helpers embedded into opt parser: `ZSTD_optLdm_*`.
  - Main parser: `ZSTD_compressBlock_opt_generic()`.
  - Exported wrappers: `ZSTD_compressBlock_btopt()`, `btultra()`, `btultra2()`, and dict/extDict variants.
  - `ZSTD_initStats_ultra()`: first-pass statistics seeding for `btultra2`.
- Dependencies:
  - Uses entropy model helpers (`HUF_*`, `FSE_*`), histogram counting (`hist.h`), binary-tree match state, repcode logic, LDM raw sequence store, and `SeqStore_t`.
- Integration role: High-compression parser that evaluates multiple sequence paths instead of greedy/lazy local choices. It is the consumer of detailed match lists and adaptive coding-cost models.
- Risks:
  - Very stateful: prices, rep histories, `nextToUpdate3`, and LDM position tracking must stay synchronized.
  - The “stretch” vs. final “sequence” representation is subtle; reverse-path reconstruction is easy to break.
  - `btultra2` deliberately mutates window/base state after a warm-up pass, so assumptions about “first block only” are critical.
  - Cost heuristics mix exact table-driven bits with approximations and decompression-speed penalties; changes can shift ratio/speed unexpectedly.
- Study notes: Read in three passes: pricing/statistics, match enumeration, then `ZSTD_compressBlock_opt_generic()`. The core insight is that `opt[]` initially stores “match then literals” states, then gets rewritten backwards into real sequences.

## `sources/mold/third-party/zstd/lib/compress/zstd_opt.h`
- Purpose: Internal declarations for optimal-parsing compressors and tree update helper.
- Important symbols/config:
  - Declares `ZSTD_updateTree()` for dictionary loading/table prep.
  - Declares `btopt`, `btultra`, `btultra2`, plus dictMatchState/extDict variants where supported.
  - Provides `ZSTD_COMPRESSBLOCK_*` macro aliases or `NULL` when excluded.
- Dependencies: Includes `zstd_compress_internal.h`.
- Integration role: Strategy-selection header for the high-compression parser family.
- Risks:
  - Variant availability is build-dependent; callers must handle excluded strategies correctly.
  - Commented limitation that `btultra2` lacks extDict/dictMatchState support is part of the API contract.
- Study notes: Small header, but useful for mapping which optimal variants exist and which are intentionally unsupported.

## `sources/mold/third-party/zstd/lib/compress/zstd_preSplit.c`
- Purpose: Implements a heuristic pre-splitter for full 128 KB blocks, detecting likely internal content boundaries before compression.
- Important symbols/config:
  - Tunables: `BLOCKSIZE_MIN`, `THRESHOLD_*`, `HASHLENGTH`, `HASHLOG_MAX`, `CHUNKSIZE`.
  - Fingerprint model: `Fingerprint`, `FPStats`, `hash2()`, `addEvents_generic()`, `recordFingerprint_generic()`, generated `FP_RECORD(rate)` functions.
  - Distance/decision logic: `fpDistance()`, `compareFingerprints()`, `mergeEvents()`, `flushEvents()`, `removeEvents()`.
  - Split strategies: `ZSTD_splitBlock_byChunks()` and `ZSTD_splitBlock_fromBorders()`.
  - Public entry: `ZSTD_splitBlock()`.
- Dependencies: Uses `hist.h` for coarse byte histograms, memory/compiler helpers, and static workspace sizing from the header.
- Integration role: Cheap front-end heuristic that suggests where to split a fixed-size block, presumably to improve compression on mixed-content blocks.
- Risks:
  - Hard-coded to 128 KB blocks; asserts rather than graceful handling.
  - Some helpers (`flushEvents`, `removeEvents`, `BLOCKSIZE_MIN`) are effectively unused in the visible path, suggesting either dead code or incomplete evolution.
  - Heuristic thresholds are empirical; changes may impact both speed and ratio non-obviously.
- Study notes: There are two distinct heuristics: fast border comparison (`level 0`) and chunk-based rolling fingerprints (`level 1-4`). The latter varies sampling rate and hash width by level.

## `sources/mold/third-party/zstd/lib/compress/zstd_preSplit.h`
- Purpose: Public internal header for the pre-splitting heuristic.
- Important symbols/config:
  - `ZSTD_SLIPBLOCK_WORKSPACESIZE 8208`.
  - Declares `ZSTD_splitBlock()` and documents strict preconditions: `level` 0..4, aligned workspace, minimum workspace size, and `blockSize == 128 KB`.
- Dependencies: Only requires `stddef.h`.
- Integration role: Minimal API contract for callers that want an internal split-point hint before compressing a block.
- Risks:
  - The macro/header spell “SLIPBLOCK” while the implementation names are “splitBlock”; this is benign but easy to misread.
  - API currently assumes fixed block size, limiting reuse.
- Study notes: Use this header mainly to confirm workspace and block-size constraints before reading the heuristic implementation.
