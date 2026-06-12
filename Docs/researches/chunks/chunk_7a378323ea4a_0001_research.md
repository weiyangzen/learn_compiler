# Chunk Research: chunk_7a378323ea4a_0001

Source: `sources/linux/lib/zstd/compress/zstd_compress.c`  
Line range: 1-5966

## Scope

This chunk covers the beginning through the legacy/initial streaming initialization boundary of the Linux kernel copy of Zstandard compression. It includes context and CDict memory management, compression parameter APIs, parameter adjustment and memory estimation, match-state reset/reuse, dictionary loading and attachment/copy decisions, sequence generation, entropy-table construction, block/frame compression paths, one-shot compression APIs, dictionary creation APIs, and CStream initialization up to `ZSTD_initCStream()` plus the start of `ZSTD_nextInputSizeHint()`.

## APIs and Entry Points

Public or exported-style APIs visible in this chunk include:

- Bounds and sizing: `ZSTD_compressBound()`, `ZSTD_sizeof_CCtx()`, `ZSTD_sizeof_CStream()`, `ZSTD_estimateCCtxSize*()`, `ZSTD_estimateCStreamSize*()`, `ZSTD_estimateCDictSize*()`, `ZSTD_sizeof_CDict()`, `ZSTD_CStreamInSize()`, `ZSTD_CStreamOutSize()`, `ZSTD_sequenceBound()`.
- CCtx lifecycle: `ZSTD_createCCtx()`, `ZSTD_createCCtx_advanced()`, `ZSTD_initStaticCCtx()`, `ZSTD_freeCCtx()`, `ZSTD_CCtx_reset()`.
- Parameter API: `ZSTD_createCCtxParams()`, `ZSTD_freeCCtxParams()`, `ZSTD_CCtxParams_reset()`, `ZSTD_CCtxParams_init()`, `ZSTD_CCtxParams_init_advanced()`, `ZSTD_cParam_getBounds()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtxParams_setParameter()`, `ZSTD_CCtx_getParameter()`, `ZSTD_CCtxParams_getParameter()`, `ZSTD_CCtx_setParametersUsingCCtxParams()`, `ZSTD_CCtx_setCParams()`, `ZSTD_CCtx_setFParams()`, `ZSTD_CCtx_setParams()`, `ZSTD_CCtx_setPledgedSrcSize()`.
- Dictionary and prefix APIs: `ZSTD_CCtx_loadDictionary_advanced()`, `ZSTD_CCtx_loadDictionary_byReference()`, `ZSTD_CCtx_loadDictionary()`, `ZSTD_CCtx_refCDict()`, `ZSTD_CCtx_refPrefix()`, `ZSTD_CCtx_refPrefix_advanced()`, `ZSTD_createCDict*()`, `ZSTD_initStaticCDict()`, `ZSTD_freeCDict()`, `ZSTD_getCParamsFromCDict()`, `ZSTD_getDictID_fromCDict()`.
- Compression APIs: `ZSTD_compressBegin*()`, `ZSTD_compressContinue*()`, `ZSTD_compressBlock*()`, `ZSTD_compressEnd*()`, `ZSTD_compress_advanced()`, `ZSTD_compress_advanced_internal()`, `ZSTD_compress_usingDict()`, `ZSTD_compressCCtx()`, `ZSTD_compress()`, `ZSTD_compress_usingCDict*()`.
- Sequence APIs: `ZSTD_getSeqStore()`, `ZSTD_seqToCodes()`, `ZSTD_generateSequences()`, `ZSTD_mergeBlockDelimiters()`, `ZSTD_referenceExternalSequences()`.
- Streaming initialization: `ZSTD_createCStream()`, `ZSTD_initStaticCStream()`, `ZSTD_createCStream_advanced()`, `ZSTD_freeCStream()`, `ZSTD_resetCStream()`, `ZSTD_initCStream_internal()`, `ZSTD_initCStream_usingCDict*()`, `ZSTD_initCStream_advanced()`, `ZSTD_initCStream_usingDict()`, `ZSTD_initCStream_srcSize()`, `ZSTD_initCStream()`.

Important internal pivots include `ZSTD_resetCCtx_internal()`, `ZSTD_reset_matchState()`, `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_internal()`, `ZSTD_compress_frameChunk()`, `ZSTD_buildSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_compressBlock_internal()`, `ZSTD_compressBlock_splitBlock()`, and `ZSTD_compressBlock_targetCBlockSize()`.

## Control Flow

The normal one-shot path is `ZSTD_compress()` -> create CCtx -> `ZSTD_compressCCtx()` -> `ZSTD_compress_usingDict()` -> derive `ZSTD_CCtx_params` from compression level/source size/dict size -> `ZSTD_compress_advanced_internal()` -> `ZSTD_compressBegin_internal()` -> `ZSTD_compressEnd_public()`. Begin/reset resolves parameters, allocates or reuses workspace, optionally inserts or attaches a dictionary, initializes block/match/entropy state, then end performs frame header emission, block compression, epilogue/checksum, and pledged-size validation.

Context reset is centralized by `ZSTD_resetCCtx_internal()`. It copies requested params into `appliedParams`, resolves LDM settings, computes window/block sizes and all workspace needs, resizes dynamic workspaces when needed, resets or reuses indices depending on overflow/dictionary size/initialization, reserves tables/buffers/seq stores, initializes compressed block state and match state, and records buffer mode and stage. Static contexts cannot resize and reject incompatible allocation paths.

Dictionary use has three main flows. Local dictionaries loaded on a CCtx are deferred as `localDict` and digested into a `CDict` by `ZSTD_initLocalDict()`. Explicit CDicts can be attached by reference through `dictMatchState` for small/unknown inputs or copied into CCtx tables for larger inputs. Raw/full dictionaries loaded directly are parsed by `ZSTD_compress_insertDictionary()`, which dispatches to raw content loading or full zstd dictionary entropy/table loading.

Block compression first updates windows and max-distance constraints, optionally pre-splits full blocks using `zstd_preSplit.h`, then chooses among target compressed block size, post-sequence block splitting, or ordinary block compression. Ordinary compression builds a `SeqStore_t`, selects an internal matchfinder or external sequence producer path, encodes literals and sequences with HUF/FSE, and falls back to raw/RLE blocks when compression is not profitable or hits compatibility corner cases.

## State and Data Structures

`ZSTD_CCtx` is the central mutable state holder: requested/applied/simple params, workspace, block states, match state, sequence store, buffers, streaming stages, dictionary references, checksum state, progress counters, LDM state, external sequence state, and optional sequence collector. `ZSTD_CDict_s` owns or references dictionary content, its own workspace, match state, compressed block state, entropy workspace, custom allocator, dictID, compression level marker, and resolved row matchfinder mode.

`ZSTD_compressedBlockState_t` carries repcodes and entropy tables. Two instances (`prevCBlock` and `nextCBlock`) are swapped by `ZSTD_blockState_confirmRepcodesAndEntropyTables()` when a compressed block is accepted. Raw/RLE fallback paths deliberately avoid accepting new entropy/repcodes and may restore simulated decompression repcodes during split-block compression.

`ZSTD_MatchState_t` owns hash/chain/hash3/tag tables, current window, next update index, loaded dictionary boundary, optional attached dictionary match state, strategy params, LDM sequence pointer, row matchfinder salt/row hash log, and optimal parser scratch. `ZSTD_reset_matchState()` allocates table shapes from resolved params and reset policy.

`SeqStore_t` holds literals, sequences, generated LL/ML/OF code buffers, maximum capacities, and long-length metadata. The block splitter derives sub-views over this structure without copying sequence content, which makes pointer/long-length adjustments central to correctness.

## Dependencies

This file depends on common zstd infrastructure for allocation/workspace (`allocations.h`, `zstd_deps.h`, `zstd_compress_internal.h`), memory and bit helpers (`mem.h`, `bits.h`), error macros, HUF/FSE entropy (`huf.h`, `fse.h`, `hist.h`), sequence/literal compression helpers, all strategy-specific matchfinders (`zstd_fast.h`, `zstd_double_fast.h`, `zstd_lazy.h`, `zstd_opt.h`), LDM (`zstd_ldm.h`), superblocks (`zstd_compress_superblock.h`), and pre-splitting (`zstd_preSplit.h`).

Key external functions/macros used but not defined in this chunk include workspace primitives `ZSTD_cwksp_*`, window helpers `ZSTD_window_*`, entropy builders/selectors `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, literal/block emitters `ZSTD_compressLiterals()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, matchfinder table fillers and block compressors, LDM generators/compressors, and parameter tables implemented later in this same source beyond the requested range.

## Risks and Edge Cases

- Stage discipline is strict. Many setters and dictionary APIs require `zcss_init`; begin/continue/end use a separate `ZSTDcs_*` stage. Misordered calls intentionally return `stage_wrong`.
- Workspace sizing and reuse are delicate. Dynamic contexts can resize and reset indices; static contexts cannot. Dirty table policies (`makeClean` vs `leaveDirty`) must match subsequent copying/initialization.
- Dictionary handling has several correctness-sensitive modes: by-reference lifetime, by-copy allocation, attached CDict match state adjacency, copied tables with tagged index stripping, full dictionary entropy validity, repcode validation, and large dictionary truncation to avoid U32 index/tag overflow.
- Row matchfinder mode is auto-resolved differently for kernel constraints, and table allocation changes when row hashing is active. CDicts store resolved row mode so CCtx use remains consistent with CDict construction.
- Pledged source size uses `pledgedSrcSizePlusOne` to represent known sizes including zero. Compatibility code still treats some public streaming `0` sizes as unknown.
- Block splitting can perturb repcode history when sub-blocks are emitted raw/RLE. The chunk contains explicit compression-side/decompression-side repcode simulation to repair offsets.
- Entropy table repeat modes are intentionally downgraded from valid to check in multiple places to avoid invalid reuse across blocks/dictionaries.
- External sequence producers cannot currently combine with LDM; error fallback depends on `enableMatchFinderFallback`.
- There are compatibility fallbacks for old decoders: avoiding first-block RLE in some cases and avoiding tiny final compressed sequence metadata that older zstd decoders mishandled.
- Several branches are compile-time conditional on excluded compressors. Parameter adjustment cascades unsupported strategies downward.

## Unresolved Cross-Chunk References

- Functions after line 5966 complete streaming compression (`ZSTD_compressStream*`, stable buffer checks, `ZSTD_compress2()`, external sequence transfer/conversion APIs, `ZSTD_flushStream()`, `ZSTD_endStream()`, and compression level tables). This chunk ends immediately before those streaming bodies.
- Forward-declared `ZSTD_getCParams_internal()`, `ZSTD_getParams_internal()`, and dedicated dictionary search helpers are implemented after this chunk and are required to understand exact level-to-parameter selection.
- `ZSTD_transferSequences_wBlockDelim()` is forward declared in this chunk and implemented later; it is central to external sequence producer behavior.
- Many strategy compressor symbols are selected here but implemented in other files included by headers (`zstd_fast`, `zstd_double_fast`, `zstd_lazy`, `zstd_opt`).
- Workspace layout, CCtx struct fields, constants, and error macros are defined in headers, especially `zstd_compress_internal.h` and common zstd headers.
