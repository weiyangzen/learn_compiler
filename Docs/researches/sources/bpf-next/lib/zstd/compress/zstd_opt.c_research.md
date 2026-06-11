# Research: sources/bpf-next/lib/zstd/compress/zstd_opt.c

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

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
