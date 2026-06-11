## `sources/mold/third-party/zstd/lib/compress/zstd_compress_internal.h`
- Purpose: central private header for `lib/compress`; defines the compressor’s core state, sequence representation, entropy table containers, window/history logic, hashing helpers, block/literal helpers, and internal entry points used across block compressors and streaming code.
- Important symbols/configuration: `SeqDef`, `SeqStore_t`, `ZSTD_getSequenceLength()`, `ZSTD_CCtx_params_s`, `ZSTD_CCtx_s`, `ZSTD_MatchState_t`, `ZSTD_window_t`, `ZSTD_dictMode_e`, `ZSTD_selectBlockCompressor()`, `ZSTD_LLcode()`, `ZSTD_MLcode()`, repcode/offbase macros, rolling-hash helpers, workspace-size macros, and overflow/window-management helpers like `ZSTD_window_enforceMaxDist()` / `ZSTD_window_correctOverflow()`.
- Dependencies: pulls in shared internals from `../common/zstd_internal.h`, bit utilities, `zstd_cwksp.h`, optional multithread support, and presplit/block-splitting support; many inline helpers rely on `MEM_*`, `BIT_*`, `HUF_*`, `FSE_*`, and debug/error macros defined elsewhere.
- Integration role: this is the contract that makes the compression submodules composable; fast/double-fast matchfinders emit `SeqStore_t`, literals/sequences encoders consume those buffers and entropy tables, and `ZSTD_CCtx` aggregates streaming, dictionary, workspace, and block-state ownership.
- Risks: long-length encoding supports only one oversized literal or match per `SeqStore_t`; many helpers assume prevalidated params and bounded indices; pointer/index overflow handling is subtle and correctness depends on maintaining cycle bits and dictionary invalidation rules.
- Study notes: read this file first to understand data flow: input window -> matchfinder emits `SeqDef` + literals -> code tables/entropy metadata -> block writer. The window/dictionary helpers explain most of the edge cases seen in fast and superblock paths.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.c`
- Purpose: implements literals-section encoding, covering raw literals, RLE literals, and Huffman-compressed literals with reuse of previous Huffman tables.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, `ZSTD_compressLiterals()`, local `allBytesIdentical()`, and `ZSTD_minLiteralsToCompress()`. Header size selection depends on literal size; compression decisions depend on strategy, `disableLiteralCompression`, `suspectUncompressible`, and BMI2.
- Dependencies: uses `zstd_compress_literals.h`, which brings in `zstd_compress_internal.h`; relies on Huffman APIs like `HUF_compress1X_repeat` / `4X_repeat`, `MEM_writeLE*`, `ZSTD_minGain()`, and block-type enums like `set_basic`, `set_rle`, `set_repeat`, `set_compressed`.
- Integration role: this is the literal encoder used by normal block compression and also conceptually mirrored by superblock sub-block literal compression; it updates `nextHuf` so later blocks can use repeat mode efficiently.
- Risks: fallback behavior is important because compressed output can expand; the `cLitSize == 1` path is ambiguous between “single-symbol alphabet” and actual one-byte compressed output, so it explicitly rechecks the source for tiny inputs.
- Study notes: the practical decision tree is: disabled/too small -> raw, single repeated byte -> RLE, otherwise try Huffman and require minimum gain. The header packing logic is ABI-relevant because it defines how literal block metadata is serialized.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.h`
- Purpose: declares the literal-compression entry points and documents preconditions for callers.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, and `ZSTD_compressLiterals()`, including workspace-alignment and minimum-size expectations.
- Dependencies: includes `zstd_compress_internal.h` for `ZSTD_hufCTables_t` and `ZSTD_minGain()`.
- Integration role: thin API boundary used by other compression units, especially the block and superblock encoders.
- Risks: callers must provide correctly aligned and sufficiently large entropy workspace; misuse here would surface as compression failures or invalid output.
- Study notes: this header is useful as the minimal call contract once the larger internal header feels too broad.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.c`
- Purpose: implements sequence entropy decisions and FSE sequence bitstream emission for literal-length, match-length, and offset-code streams.
- Important symbols/configuration: `kInverseProbabilityLog256`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`. The code distinguishes `set_basic`, `set_rle`, `set_repeat`, and `set_compressed`, and switches heuristics by compression strategy.
- Dependencies: uses `zstd_compress_sequences.h`, FSE and BIT stream APIs, default normalization tables and symbol bit tables from shared zstd internals, plus workspace-backed normalization/build helpers.
- Integration role: after matchfinders and `ZSTD_seqToCodes()` have produced sequence codes, this file chooses the sequence encoding mode, builds/reuses FSE tables, and serializes the actual compressed sequence stream consumed by decoders.
- Risks: repeat/default/compressed selection is heuristic for fast strategies and cost-based for slower ones; correctness depends on `count`, `codeTable`, and previous tables being consistent. Long-offset handling is especially delicate because it splits offset bits around stream accumulator limits.
- Study notes: the three main phases are cost estimation, table construction, then reverse-order FSE encoding. The low-probability normalization heuristic and the long-offset path are the parts most worth tracing carefully.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.h`
- Purpose: public-to-`lib/compress` declaration surface for sequence entropy selection, FSE table building, and sequence bitstream encoding.
- Important symbols/configuration: `ZSTD_DefaultPolicy_e`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`.
- Dependencies: includes `zstd_compress_internal.h`, `../common/fse.h`, and `../common/zstd_internal.h`.
- Integration role: used by entropy-building code and superblock compression to share sequence-compression primitives without exposing implementation details globally.
- Risks: the API assumes callers pass coherent counts, symbol ranges, default norms, and workspace sizes; there are few safety rails at the declaration level.
- Study notes: treat this as the compact map of what sequence-compression services exist before reading the larger `.c` file.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_superblock.c`
- Purpose: splits a “super block” into multiple zstd sub-blocks targeting `targetCBlockSize`, reusing a single entropy analysis where possible.
- Important symbols/configuration: `ZSTD_compressSubBlock_literal()`, `ZSTD_compressSubBlock_sequences()`, `ZSTD_compressSubBlock()`, `ZSTD_estimateSubBlockSize*()`, `sizeBlockSequences()`, `ZSTD_compressSubBlock_multi()`, and `ZSTD_compressSuperBlock()`. It tracks whether literal/sequence entropy headers have been written and uses estimated budgets to partition sequences.
- Dependencies: includes zstd internals, histogram counting, sequence/literal compressors, and entropy metadata types from `zstd_compress_internal.h`.
- Integration role: sits above ordinary block compression when `targetCBlockSize` is active; it consumes the already-built `zc->seqStore`, builds block entropy stats once, then emits multiple compressed blocks or falls back to uncompressed tails.
- Risks: several compatibility guards intentionally avoid producing tiny compressed sequence sections that older zstd decoders mis-handle; if entropy tables never get written when required, the whole optimization is abandoned. Repcodes must be recomputed if trailing data is emitted raw.
- Study notes: the key design is “estimate first, then partition, then compress, with graceful fallback.” This file is mainly policy/orchestration; the actual entropy coding stays delegated to literals/sequences helpers.

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_superblock.h`
- Purpose: declares the superblock compression entry point used when target compressed block sizing is enabled.
- Important symbols/configuration: `ZSTD_compressSuperBlock(ZSTD_CCtx*, ...)`.
- Dependencies: only includes `../zstd.h` for `ZSTD_CCtx`.
- Integration role: small interface layer between higher-level compression control flow and the multi-sub-block implementation.
- Risks: none visible here beyond the fact that it exposes an alternate block emission path with different block-layout behavior.
- Study notes: this header is intentionally minimal; nearly all complexity is in the `.c` implementation.

## `sources/mold/third-party/zstd/lib/compress/zstd_cwksp.h`
- Purpose: implements zstd’s compression workspace arena allocator, packing objects, tables, aligned/init-once buffers, and generic buffers into one reusable allocation.
- Important symbols/configuration: `ZSTD_cwksp`, allocation phases `ZSTD_cwksp_alloc_phase_e`, static-vs-dynamic mode, alignment/redzone constants, reservation helpers like `ZSTD_cwksp_reserve_object()`, `reserve_table()`, `reserve_aligned64()`, `reserve_buffer()`, and lifecycle helpers `ZSTD_cwksp_init()`, `clear()`, `clean_tables()`, `free()`.
- Dependencies: shared allocation/custom-memory APIs, portability/compiler helpers, sanitizer hooks, and zstd internal/debug utilities.
- Integration role: underpins `ZSTD_CCtx` memory ownership and reuse. Compression tables, match state arrays, temporary workspaces, and optional embedded objects all live here, making parameter changes and context reuse cheaper than repeated system allocations.
- Risks: allocation order is strict by design; reserving in the wrong phase fails. Table-validity tracking is subtle because performance depends on reusing uncleared tables safely, while ASAN/MSAN support depends on poisoning/unpoisoning the right regions.
- Study notes: the workspace layout comment is the most important part. After that, track `objectEnd`, `tableEnd`, `tableValidEnd`, `allocStart`, and `initOnceStart`; they define almost all allocator behavior.

## `sources/mold/third-party/zstd/lib/compress/zstd_double_fast.c`
- Purpose: implements the “double fast” matchfinder/block compressor variants for no-dictionary, `dictMatchState`, and ext-dict modes, plus double-hash-table filling.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable*()`, `ZSTD_compressBlock_doubleFast_*`, `ZSTD_GEN_DFAST_FN`, and the public wrappers `ZSTD_compressBlock_doubleFast()`, `_dictMatchState()`, `_extDict()`. It uses both a long hash table and a short hash table (`chainTable`) and supports `minMatch` specializations 4..7.
- Dependencies: relies heavily on `zstd_compress_internal.h` helpers for hashing, counting, repcode updates, sequence storage, dictionary/window helpers, and short-cache tagged dictionary tables.
- Integration role: this is one of the strategy-specific block compressors selectable via `ZSTD_selectBlockCompressor()`. It emits `SeqStore_t` data for later entropy coding.
- Risks: many branches are optimized around pointer/index validity and intentionally use branchless or semi-branchless patterns; correctness depends on tight relationships between prefix limits, dictionary index translation, repcode validity, and complementary hash insertions after a match.
- Study notes: compare the three generic functions by dictionary mode rather than reading top-to-bottom. The main algorithmic pattern is aggressive dual-hash probing plus immediate repcode chaining after storing a match.

## `sources/mold/third-party/zstd/lib/compress/zstd_double_fast.h`
- Purpose: declares the double-fast table-fill and block-compression entry points and maps them to strategy macros when enabled.
- Important symbols/configuration: `ZSTD_fillDoubleHashTable()`, `ZSTD_compressBlock_doubleFast*()`, and the `ZSTD_COMPRESSBLOCK_DOUBLEFAST*` macros, which collapse to `NULL` when `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` is set.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: compile-time bridge allowing strategy dispatch code to include or omit the double-fast implementation cleanly.
- Risks: feature exclusion changes these symbols to `NULL`, so callers must use the strategy-selection layer correctly rather than assuming direct availability.
- Study notes: this header mostly exists for build-time wiring, not algorithmic logic.

## `sources/mold/third-party/zstd/lib/compress/zstd_fast.c`
- Purpose: implements the “fast” matchfinder/block compressor family for no-dictionary, attached-dictionary (`dictMatchState`), and ext-dict modes, plus single-hash-table filling.
- Important symbols/configuration: `ZSTD_fillHashTable*()`, `ZSTD_match4Found_cmov()` / `_branch()`, `ZSTD_compressBlock_fast_*` generics and wrappers, and macro-generated specializations by `minMatch`. The no-dict path explicitly pipelines hash/table/load/compare work across adjacent positions.
- Dependencies: uses `zstd_compress_internal.h` for hashing, counting, repcode/offbase handling, window helpers, and sequence emission; dict paths additionally rely on short-cache tagged CDict tables from the internal header.
- Integration role: this is the main low-latency block compressor for `ZSTD_fast`-style strategies. It produces sequences directly into `SeqStore_t`, feeding later literals/sequences entropy coding.
- Risks: performance tricks drive structure here: pipelining, conditional moves, saved-invalid rep offsets, and ext-dict index rebasing. Those same tricks make edge cases easy to break, especially around repcode restoration, prefix/dict boundaries, and skipped tail positions.
- Study notes: the long comment above `ZSTD_compressBlock_fast_noDict_generic()` is the best guide to the intended microarchitecture. Read the no-dict path first, then compare how dict/ext-dict variants adapt match lookup and repcode checks.

## `sources/mold/third-party/zstd/lib/compress/zstd_fast.h`
- Purpose: declares the fast matchfinder table-fill and block-compression entry points.
- Important symbols/configuration: `ZSTD_fillHashTable()`, `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, and `ZSTD_compressBlock_fast_extDict()`.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: small strategy-specific interface used by the compressor’s block-compressor selection logic.
- Risks: none in the header itself; correctness concerns live in the implementation and in how callers choose the right dict mode.
- Study notes: use this as the quick index for the fast-path implementation family.
