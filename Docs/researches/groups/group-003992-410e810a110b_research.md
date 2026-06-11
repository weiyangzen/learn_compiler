## `sources/bpf-next/lib/zstd/compress/zstd_lazy.c`
Purpose: implements Zstd’s greedy/lazy-family block compressors plus their match finders. The file covers three search backends: hash chain (`ZSTD_HcFindBestMatch`), binary tree / DUBT (`ZSTD_BtFindBestMatch`, `ZSTD_DUBT_*`), and SIMD row-hash (`ZSTD_RowFindBestMatch`), then plugs them into lazy parse loops (`ZSTD_compressBlock_lazy_generic()` and `_extDict_generic()`).

Important symbols/configuration:
- `kLazySkippingStep` gates `ms->lazySkipping`, a speed mode that stops inserting every position once scans get sparse.
- Dedicated dictionary search is built around `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` and `ZSTD_dedicatedDictSearch_lazy_search()`, using oversized hash buckets defined in `zstd_lazy.h`.
- Row-hash mode uses `ms->tagTable`, `ms->hashCache`, `ms->rowHashLog`, `ms->hashSalt`, `ZSTD_ROW_HASH_TAG_BITS`, and architecture-specific SSE2 / NEON mask generation.
- Macro-generated dispatchers (`GEN_ZSTD_*_SEARCH_FN`, `ZSTD_searchMax`) specialize on `dictMode`, `mls`, and `rowLog` to avoid indirect calls in hot paths.

Dependencies/integration:
- Deeply coupled to `ZSTD_MatchState_t`, window/dictionary bookkeeping, repcode encoding (`OFFSET_TO_OFFBASE`, `REPCODE1_TO_OFFBASE`), and sequence output via `ZSTD_storeSeq()`.
- Uses `ZSTD_count()`, `ZSTD_count_2segments()`, `MEM_read32()`, prefetch macros, and architecture intrinsics from common internals.
- Exported block compressors are the strategy entry points used elsewhere by compressor selection.

Risks:
- Heavy reliance on pointer arithmetic and “safe if caller respected bounds” assertions (`ip <= iend-8`, `match+4 <= dictEnd`, etc.); misuse can corrupt trees or read out of bounds.
- Dictionary/extDict/dictMatchState branches are easy to regress because the same algorithm has subtly different base pointers and validity windows.
- Lazy-skipping and `nextToUpdate` skipping are performance heuristics that intentionally sacrifice some ratio; bugs here can silently reduce compression or miss matches.
- Macro specialization and ISA-specific paths complicate debugging and code size.

Study notes:
- Read this as two layers: match-finder maintenance/search first, parse loop second.
- `offBase` is not always a raw offset; it may encode repcodes, so follow `OFFBASE_*` helpers carefully.
- The file exposes a clear strategy matrix: greedy/lazy/lazy2/btlazy2 × noDict/extDict/dictMatchState/dedicatedDictSearch × optional row-hash.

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

## `sources/bpf-next/lib/zstd/compress/zstd_ldm.h`
Purpose: header for LDM configuration, sequence generation, and block-compression integration.

Important symbols/configuration:
- `ZSTD_LDM_DEFAULT_WINDOW_LOG` exposes the default window baseline.
- Declares the major API surface: hash-table fill, sequence generation, LDM-aware block compression, sequence skipping, and sizing helpers.

Dependencies/integration:
- Pulls types from `zstd_compress_internal.h` and `<linux/zstd.h>`.
- Documents caller obligations: `ZSTD_window_update()` must already reflect the whole input; `ZSTD_ldm_blockCompress()` assumes block-sized source but may consume oversized predefined sequences.

Risks:
- Header comments call out subtle usage rules, especially around skipping bytes not passed into `ZSTD_ldm_blockCompress()`.
- Footer comment says `#endif /* ZSTD_FAST_H */`, which appears to be a stale comment only; harmless but mildly misleading.

Study notes:
- Best starting point for understanding LDM public semantics before diving into `zstd_ldm.c`.
- Distinguishes the two skip functions more clearly than the implementation.

## `sources/bpf-next/lib/zstd/compress/zstd_ldm_geartab.h`
Purpose: provides the 256-entry constant lookup table for the gear rolling hash used by LDM split detection.

Important symbols/configuration:
- `static UNUSED_ATTR const U64 ZSTD_ldm_gearTab[256]`.

Dependencies/integration:
- Included only for `U64` and `UNUSED_ATTR`; consumed by `ZSTD_ldm_gear_reset()` and `ZSTD_ldm_gear_feed()`.

Risks:
- Pure data table; main risk is accidental modification, since LDM split distribution quality depends on these constants.

Study notes:
- No logic here; treat as algorithmic tuning data.
- Because it is `static` in the header, each translation unit including it gets its own internal copy.

## `sources/bpf-next/lib/zstd/compress/zstd_opt.c`
Purpose: implements the optimal parser (`btopt`, `btultra`, `btultra2`) using binary-tree match discovery plus a dynamic-programming price model over literals, match lengths, and offsets. Also integrates LDM candidate matches into that search.

Important symbols/configuration:
- Pricing model: `BITCOST_ACCURACY`, `WEIGHT()`, `ZSTD_bitWeight()`, `ZSTD_fracWeight()`, `ZSTD_getMatchPrice()`, `ZSTD_litLengthPrice()`, `ZSTD_rawLiteralsCost()`.
- Frequency/stat maintenance: `ZSTD_rescaleFreqs()`, `ZSTD_updateStats()`, base price caches in `optState_t`.
- Binary-tree helpers: `ZSTD_updateTree_internal()`, `ZSTD_insertBtAndGetAllMatches()`, `ZSTD_selectBtGetAllMatches()`.
- LDM integration via `ZSTD_optLdm_t`, `ZSTD_opt_getNextMatchAndUpdateSeqStore()`, and `ZSTD_optLdm_maybeAddMatch()`.
- Main parser: `ZSTD_compressBlock_opt_generic()`, with wrappers for `btopt`, `btultra`, and dictionary variants.
- `ZSTD_initStats_ultra()` implements btultra2’s first-block double-pass stat seeding.

Dependencies/integration:
- Uses `hist.h`, FSE/HUF symbol cost tables, repcode helpers, and the shared match-state / sequence-store machinery.
- Consumes `ms->ldmSeqStore` populated by LDM when present.
- Exports `ZSTD_updateTree()` for dictionary loading and multiple block compressors for higher compression strategies.

Risks:
- This is one of the densest control-flow areas: prices, rep histories, and sequence reconstruction are all updated in different phases.
- DP table entries temporarily represent “stretches” (match then literals) and later get rewritten into “sequences” (literals then match); misunderstand that and the reverse traversal looks wrong.
- The code relies on many subtle invariants around `last_pos`, `cur`, `mlen`, and bounds like `ZSTD_OPT_NUM`; off-by-one bugs would be severe.
- btultra2’s warmup pass assumes first block, no dictionary, no LDM, and no prior prefix history.

Study notes:
- Read in three passes: price/stat model, match generation, then `ZSTD_compressBlock_opt_generic()` forward/backward DP.
- LDM here is advisory, unlike the non-optimal LDM path in `zstd_ldm.c`.
- `matches[]` is ordered by increasing match length and is capped by `ZSTD_OPT_NUM`.

## `sources/bpf-next/lib/zstd/compress/zstd_opt.h`
Purpose: header for optimal-parser block compressors and the shared tree-update helper.

Important symbols/configuration:
- Declares `ZSTD_updateTree()` when any BT-based compressor is enabled.
- Declares `btopt`, `btultra`, `btultra2`, and their dict/extDict variants.
- Macro aliases map disabled build options to `NULL`.

Dependencies/integration:
- Depends on `zstd_compress_internal.h` types and the same compile-time exclusion matrix used in the implementation.

Risks:
- Callers must tolerate `NULL` compressor pointers when features are excluded.
- Header comments note the absence of btultra2 dict/extDict variants; caller selection logic must respect that.

Study notes:
- Best viewed as the optimal-parser dispatch surface rather than a logic-bearing file.

## `sources/bpf-next/lib/zstd/compress/zstd_preSplit.c`
Purpose: implements a heuristic pre-splitter for fixed 128 KB blocks, attempting to choose a better internal split point when the block’s byte-pattern distribution changes.

Important symbols/configuration:
- Threshold constants: `BLOCKSIZE_MIN`, `THRESHOLD_PENALTY_RATE`, `THRESHOLD_BASE`, `THRESHOLD_PENALTY`.
- Fingerprinting parameters: `HASHLENGTH`, `HASHLOG_MAX`, `HASHTABLESIZE`, `KNUTH`.
- Core data structures: `Fingerprint` and `FPStats`.
- Two strategies:
  - `ZSTD_splitBlock_fromBorders()`: cheap compare of start/end fingerprints, then choose `32 KB`, `64 KB`, or `96 KB`.
  - `ZSTD_splitBlock_byChunks()`: chunk-by-chunk scan over `8 KB` segments with multiple sampling levels.
- Public entry point: `ZSTD_splitBlock()` with `level` 0..4.

Dependencies/integration:
- Uses `HIST_add()` for raw byte histograms and generic fingerprint hashing helpers built locally.
- Requires caller-supplied aligned workspace sized by `ZSTD_SLIPBLOCK_WORKSPACESIZE`.

Risks:
- Strict assumptions: only full `128 KB` blocks are accepted; many assertions depend on that.
- `BLOCKSIZE_MIN` is defined but not used in visible code, suggesting either stale tuning or use elsewhere.
- `flushEvents()` and `removeEvents()` are dead in this snippet except for `(void)` suppression, so incremental designs were likely abandoned.

Study notes:
- This is a heuristic splitter, not entropy coding or match finding.
- The algorithm compares normalized sampled 2-byte fingerprints rather than exact content.
- Level 0 is a very cheap border/middle heuristic; levels 1..4 trade more work for better split detection.

## `sources/bpf-next/lib/zstd/compress/zstd_preSplit.h`
Purpose: public interface for the pre-split heuristic.

Important symbols/configuration:
- `ZSTD_SLIPBLOCK_WORKSPACESIZE 8208`.
- Declares `ZSTD_splitBlock()` and documents constraints on `level`, workspace alignment/size, and the current “128 KB only” limitation.

Dependencies/integration:
- Minimal header; only depends on `size_t` from `<linux/types.h>`.

Risks:
- The macro name is `SLIPBLOCK`, while the API is `splitBlock`; likely historical naming drift but easy to misread.
- Callers must respect the workspace contract and fixed block-size assumption.

Study notes:
- Read this header with `zstd_preSplit.c`; most practical behavior is encoded in assertions rather than type signatures alone.
