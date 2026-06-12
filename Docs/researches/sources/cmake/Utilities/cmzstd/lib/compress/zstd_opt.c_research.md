# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_opt.c

## Purpose
Implements the optimal-parsing compressors (`btopt`, `btultra`, `btultra2`) and the supporting binary-tree match enumeration, sequence pricing model, adaptive symbol statistics, and optional LDM candidate incorporation used to choose the cheapest parse through a block.

## Important APIs/Data Structures
- Pricing/statistics core:
  `ZSTD_bitWeight()`, `ZSTD_fracWeight()`, `ZSTD_rescaleFreqs()`, `ZSTD_rawLiteralsCost()`, `ZSTD_litLengthPrice()`, `ZSTD_getMatchPrice()`, `ZSTD_updateStats()`, and `ZSTD_setBasePrices()`.
- Tree maintenance and match enumeration:
  `ZSTD_insertBt1()`, `ZSTD_updateTree_internal()`, `ZSTD_updateTree()`, `ZSTD_insertBtAndGetAllMatches()`, `ZSTD_btGetAllMatches_internal()`, and `ZSTD_selectBtGetAllMatches()`.
- LDM bridge for the optimal parser:
  `ZSTD_optLdm_t`, `ZSTD_opt_getNextMatchAndUpdateSeqStore()`, `ZSTD_optLdm_maybeAddMatch()`, and `ZSTD_optLdm_processMatchCandidate()`.
- Main parser:
  `ZSTD_compressBlock_opt_generic()` plus wrappers `ZSTD_compressBlock_btopt()`, `ZSTD_compressBlock_btultra()`, `ZSTD_compressBlock_btultra2()`, and dictionary/ext-dict variants.
- State is centered on `optState_t`, especially `priceTable`, `matchTable`, literal/match/offcode frequency arrays, compression-mode flags, and cost tables.

## Control Flow
- Each block starts by rescaling or initializing entropy-model statistics in `ZSTD_rescaleFreqs()`. First blocks can seed from dictionary symbol tables or from raw source histograms and baseline sequence frequencies.
- Match finding uses binary-tree search only. `ZSTD_updateTree_internal()` advances the tree, and `ZSTD_insertBtAndGetAllMatches()` gathers ordered match candidates including repcodes and, when enabled, dictionary-match-state candidates.
- `ZSTD_compressBlock_opt_generic()` performs a forward dynamic-programming pass. For each relative position it:
  computes the best literal continuation,
  requests all matches at that position,
  optionally injects a long-distance candidate from `ms->ldmSeqStore`,
  and updates future positions with the cheapest known price.
- If a very long match exceeds `sufficient_len` or approaches parser limits, the code short-circuits into immediate encoding instead of exploring more states.
- After the forward pass, `_shortestPath` walks backward through the chosen stretches, rewrites them into actual sequences, updates repcode history, updates adaptive statistics, and emits sequences with `ZSTD_storeSeq()`.
- `btultra2` may perform a full first pass through `ZSTD_initStats_ultra()` to collect better statistics, then reset the sequence store and virtual history before the real parse.

## Dependencies
- Direct includes: `zstd_compress_internal.h`, `hist.h`, and `zstd_opt.h`.
- Depends heavily on entropy helpers and tables defined elsewhere: FSE/HUF state access, `LL_bits`, `ML_bits`, `ZSTD_LLcode`, `ZSTD_MLcode`, repcode history helpers, `ZSTD_storeSeq()`, and `ZSTD_resetSeqStore()`.
- Integrates with external LDM production through `ms->ldmSeqStore`, but only consumes it as candidate matches rather than blindly accepting it.

## Integration Points
- Exports the block compressors selected for `btopt`, `btultra`, and `btultra2` strategies.
- Provides `ZSTD_updateTree()` for dictionary loading or prefill flows outside this file.
- Shares the same `ZSTD_MatchState_t` and sequence store machinery as lazy and fast compressors, but with a more expensive all-matches API and adaptive price model.
- Uses `RawSeqStore_t` from LDM as an auxiliary candidate stream, making this file the convergence point between long-distance matching and optimal parsing.

## Risks
- The dynamic-programming tables rely on many size and price invariants; off-by-one errors around `last_pos`, `mlen`, and reverse reconstruction would corrupt the parse.
- Multiple heuristic shortcuts intentionally trade exhaustive search for speed, especially in `optLevel==0` and the large-match early exits; ratio regressions can be subtle.
- `btultra2` temporarily rewrites window fields during the stats-seeding pass, so incorrect assumptions about “first block, no dictionary, no LDM” would leave state inconsistent.
- LDM candidate integration is conservative and positional; mismatched `posInSequence` handling could silently drop or misalign candidates.

## Test/Build Signals
- Feature gating is controlled by `ZSTD_EXCLUDE_BTLAZY2_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_BTOPT_BLOCK_COMPRESSOR`, and `ZSTD_EXCLUDE_BTULTRA_BLOCK_COMPRESSOR`.
- The file is assert-heavy and logs detailed cost decisions under debug builds, providing strong diagnostic signals when parser invariants fail.
- Effective coverage needs first-block vs later-block cases, dictionary-seeded stats, ext-dict and dict-match-state paths, minMatch 3 and 4+, LDM-assisted optimal parsing, and the `btultra2` two-pass initialization path.
