# Chunk Research: chunk_b2254db454e5_0001

Source path: `sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress.c`  
Line range: 1-5998

## Scope

This chunk covers the first major part of zstd's compressor implementation: one-shot/context memory management, compression parameter APIs, dictionary/prefix/CDict setup, match-state reset and table allocation, sequence-store construction, entropy/block compression, frame header/body/epilogue writing, deprecated block/frame APIs, dictionary ingestion, CDict construction/use, and the beginning of streaming setup through `ZSTD_initCStream_internal()`.

The file continues past this chunk, so streaming state-machine completion, sequence/literal external APIs, final compression level tables, and related tail helpers are unresolved cross-chunk references.

## APIs And Entry Points

- Context lifecycle:
  - `ZSTD_createCCtx()`, `ZSTD_createCCtx_advanced()`, `ZSTD_initStaticCCtx()`
  - `ZSTD_freeCCtx()`, `ZSTD_sizeof_CCtx()`, `ZSTD_sizeof_CStream()`
  - `ZSTD_getSeqStore()` exposes the current `SeqStore_t` for dictBuilder/private users.
- Parameter object lifecycle:
  - `ZSTD_createCCtxParams()`, internal advanced allocator, `ZSTD_freeCCtxParams()`
  - `ZSTD_CCtxParams_reset()`, `ZSTD_CCtxParams_init()`, `ZSTD_CCtxParams_init_advanced()`
  - `ZSTD_CCtxParams_setParameter()`, `ZSTD_CCtxParams_getParameter()`
  - `ZSTD_CCtx_setParameter()`, `ZSTD_CCtx_getParameter()`, `ZSTD_CCtx_setParametersUsingCCtxParams()`
  - compatibility setters `ZSTD_CCtx_setCParams()`, `ZSTD_CCtx_setFParams()`, `ZSTD_CCtx_setParams()`, `ZSTD_CCtx_setPledgedSrcSize()`.
- Parameter derivation and sizing:
  - `ZSTD_cParam_getBounds()`, `ZSTD_checkCParams()`, `ZSTD_clampCParams()`, `ZSTD_adjustCParams()`
  - `ZSTD_cycleLog()`, `ZSTD_getCParamsFromCCtxParams()`
  - `ZSTD_estimateCCtxSize*()`, `ZSTD_estimateCStreamSize*()`, `ZSTD_estimateCDictSize*()`.
- Dictionary/reference APIs:
  - `ZSTD_CCtx_loadDictionary_advanced()`, `ZSTD_CCtx_loadDictionary()`, `ZSTD_CCtx_loadDictionary_byReference()`
  - `ZSTD_CCtx_refCDict()`, `ZSTD_CCtx_refPrefix()`, `ZSTD_CCtx_refPrefix_advanced()`, `ZSTD_CCtx_refThreadPool()`
  - `ZSTD_CCtx_reset()`.
- Compression execution APIs:
  - `ZSTD_compressBegin_advanced_internal()`, `ZSTD_compressBegin_advanced()`
  - `ZSTD_compressBegin_usingDict()`, `ZSTD_compressBegin()`
  - `ZSTD_compressContinue_public()`, `ZSTD_compressContinue()`
  - `ZSTD_compressEnd_public()`, `ZSTD_compressEnd()`
  - `ZSTD_compress_advanced_internal()`, `ZSTD_compress_advanced()`, `ZSTD_compress_usingDict()`, `ZSTD_compressCCtx()`, `ZSTD_compress()`, `ZSTD_compress2()`
  - deprecated/raw-block wrappers `ZSTD_getBlockSize()`, `ZSTD_compressBlock()`, `ZSTD_copyCCtx()`.
- Sequence APIs in this chunk:
  - `ZSTD_sequenceBound()`, `ZSTD_generateSequences()`, `ZSTD_mergeBlockDelimiters()`
  - `ZSTD_seqToCodes()`, `ZSTD_resetSeqStore()`.
- CDict APIs:
  - `ZSTD_createCDict_advanced()`, `ZSTD_createCDict_advanced2()`, `ZSTD_createCDict()`, `ZSTD_createCDict_byReference()`
  - `ZSTD_initStaticCDict()`, `ZSTD_freeCDict()`, `ZSTD_sizeof_CDict()`
  - `ZSTD_getCParamsFromCDict()`, `ZSTD_getDictID_fromCDict()`
  - `ZSTD_compressBegin_usingCDict*()`, `ZSTD_compress_usingCDict*()`.
- Streaming APIs started in this range:
  - `ZSTD_createCStream()`, `ZSTD_createCStream_advanced()`, `ZSTD_initStaticCStream()`, `ZSTD_freeCStream()`
  - `ZSTD_CStreamInSize()`, `ZSTD_CStreamOutSize()`
  - `ZSTD_resetCStream()`, beginning of `ZSTD_initCStream_internal()`.

## Control Flow

### Context And Parameter Initialization

`ZSTD_createCCtx_advanced()` validates that custom alloc/free are paired, allocates a `ZSTD_CCtx`, zeroes it via `ZSTD_initCCtx()`, records BMI2 support, then resets parameters. Static contexts use caller-provided 8-byte-aligned workspace and reserve the `ZSTD_CCtx`, two compressed block states, and a temporary workspace from `ZSTD_cwksp`.

Parameter setup separates requested parameters from resolved/applied parameters:

- User-facing setters store values into `requestedParams`.
- `ZSTD_CCtx_setParameter()` rejects most changes outside `zcss_init`; only selected compression-table parameters can be updated mid-stream and then mark `cParamsChanged`.
- Auto switches are resolved by helpers:
  - row match finder: greedy/lazy/lazy2 plus sufficiently large window
  - post block splitter: `btopt+` and large window
  - LDM: `btopt+` and very large window
  - max block size defaults to `ZSTD_BLOCKSIZE_MAX`
  - external repcode search defaults by compression level.

`ZSTD_getCParamsFromCCtxParams()` derives cParams from compression level/source/dictionary mode, applies explicit overrides, optionally forces LDM window, then calls `ZSTD_adjustCParams_internal()` to shrink tables for small input/dictionaries and to respect tagged-index and row-hash limits.

### Workspace And Match-State Reset

`ZSTD_resetCCtx_internal()` is the central reset path. It copies resolved params into `appliedParams`, adjusts LDM params, computes window size, block size, max sequence counts, input/output buffer sizes, and max LDM sequence counts. It estimates required workspace, resizes dynamic workspaces when too small or wasteful, and refuses resize for static contexts.

After clearing workspace it resets counters and frame state:

- `isFirstBlock = 1`
- `pledgedSrcSizePlusOne = pledgedSrcSize + 1`
- `consumedSrcSize = 0`, `producedCSize = 0`
- `stage = ZSTDcs_init`
- `dictID = 0`, `dictContentSize = 0`
- checksum state is reset.

It then resets `prevCBlock`, allocates match tables through `ZSTD_reset_matchState()`, reserves sequence/literal/code buffers, optional LDM hash/bucket storage, optional external sequence buffer, and buffered streaming buffers. Index reset is forced when indices approach overflow, a dictionary is too large, or the context was not initialized.

`ZSTD_reset_matchState()` allocates hash, chain, hash3, optional row tag table, and optional optimal-parser cost tables. It can either clean tables or leave them dirty for immediate CDict/context copying. Row match finder reset uses salted tag tables for CCtx resets and zero salt for CDict resets.

### Dictionary And CDict Paths

Local dictionaries are first recorded in `cctx->localDict` by copy or reference. `ZSTD_initLocalDict()` lazily converts that local dict into a CDict using `ZSTD_createCDict_advanced2()` and attaches it to the context.

`ZSTD_compressBegin_internal()` chooses between:

- attaching or copying an existing CDict when source size and preferences favor CDict parameters;
- resetting the CCtx and loading dictionary content directly otherwise.

CDict attach (`ZSTD_resetCCtx_byAttachingCDict()`) lets the working match state reference the CDict match state as `dictMatchState`, copies entropy/repcodes, and adjusts the working window so dictionary indices are valid. CDict copy (`ZSTD_resetCCtx_byCopyingCDict()`) copies hash/chain/tag tables and dictionary offsets into the working match state; tagged indices are untagged when copied from short-cache CDicts.

Dictionary ingestion is split by format:

- raw content dictionaries call `ZSTD_loadDictionaryContent()`
- full zstd dictionaries call `ZSTD_loadZstdDictionary()`, which loads entropy via `ZSTD_loadCEntropy()` and then indexes the dictionary content.

`ZSTD_loadDictionaryContent()` trims overly large dictionaries to indexable suffixes, updates match and optional LDM windows, sets `loadedDictEnd`, chooses table loaders by strategy, and handles row match finder, dedicated dictionary search, chain, double-fast, and binary-tree loaders. Full-dictionary entropy loading validates HUF/FSE tables, repcodes, and offset coverage for dictionary content plus 128 KB.

CDict creation allocates one contiguous workspace, reserves the CDict object, entropy workspace, optional copied dictionary content, and match-state tables, then calls `ZSTD_initCDict_internal()` to reset state and pre-load dictionary content. Dedicated dictionary search may replace requested cParams with special DDS parameters, falling back if unsupported.

### Sequence Store And Block Compression

`ZSTD_buildSeqStore()` builds internal sequences for one block. It skips tiny blocks, resets the sequence store, connects optimal parser entropy cost state, copies previous repcodes into `nextCBlock`, then selects one of several parse sources:

- precomputed external LDM raw sequences in `externSeqStore`
- generated LDM sequences
- external sequence producer callback
- built-in strategy-specific block compressor from `ZSTD_selectBlockCompressor()`.

External sequence producer results are post-processed to ensure a block delimiter exists. If invalid and fallback is enabled, the internal parser is used. External sequence producer plus LDM is explicitly unsupported in this chunk.

`ZSTD_selectBlockCompressor()` maps `(dictMode, strategy, rowMatchFinder)` to a concrete block compressor function from `zstd_fast.h`, `zstd_double_fast.h`, `zstd_lazy.h`, `zstd_opt.h`, and dedicated dictionary-search variants. Row match finder is only valid for greedy/lazy/lazy2.

### Entropy Encoding

`ZSTD_entropyCompressSeqStore_internal()` compresses literals, writes sequence headers, builds FSE statistics, and encodes sequences. It uses:

- `ZSTD_compressLiterals()` for literal sections
- `HIST_countFast_wksp()` and `ZSTD_buildCTable()` for LL/OF/ML tables
- `ZSTD_selectEncodingType()` for basic/rle/repeat/compressed decisions
- `ZSTD_encodeSequences()` for sequence bitstreams.

It handles old decoder compatibility by returning 0 when the final compressed count table plus bitstream would trigger the zstd <= 1.3.4 short-buffer bug. The wrapper with external literal buffer falls back to raw block size when entropy compression returns 0.

For block splitting and target compressed-block size, this chunk also builds entropy statistics without immediately writing final output. `ZSTD_buildBlockEntropyStats*()` produces metadata and next entropy tables; `ZSTD_estimateBlockSize*()` estimates literal and sequence contribution; `ZSTD_deriveSeqStoreChunk()` slices a sequence store into partitions while preserving long-length semantics and literal pointers.

### Block, Frame, And One-Shot Compression

`ZSTD_compressBlock_internal()` builds a seqStore, optionally copies sequences out for `ZSTD_generateSequences()`, entropy-compresses the block, may emit RLE for small non-first frame blocks, updates entropy/repcodes on successful compression, and downgrades repeated offcode mode from valid to check after first block.

Alternative block paths:

- `ZSTD_compressBlock_splitBlock()` derives partitions using block-split heuristics and compresses each partition with `ZSTD_compressSeqStore_singleBlock()`.
- `ZSTD_compressBlock_targetCBlockSize()` uses superblock compression and falls back to raw blocks if size constraints cannot be honored.

`ZSTD_compress_frameChunk()` loops over source blocks, optionally pre-splits full blocks with `ZSTD_splitBlock()`, corrects match-state overflow, enforces dictionary/window max distance, selects target-size, post-split, or normal block path, updates savings, advances pointers, and marks the context ending on the final chunk.

Frame flow:

1. `ZSTD_compressBegin_internal()` resolves/reset/load dict.
2. `ZSTD_compressContinue_internal()` writes the frame header on the first framed call, updates windows, compresses a frame chunk or raw block, updates consumed/produced counters, and validates pledged size.
3. `ZSTD_writeEpilogue()` writes an empty final block if needed, emits checksum when enabled, verifies consumed size matches pledge, and resets stage to `ZSTDcs_created`.
4. one-shot wrappers compose begin/end and select stack, heap, or caller context based on `ZSTD_COMPRESS_HEAPMODE`.

Frame header helpers write the zstd magic number unless magicless format is selected, encode dictionary ID, checksum flag, single-segment flag, window log, and frame content size. Skippable frames and last empty blocks are also exposed in this chunk.

## State

Key mutable state in `ZSTD_CCtx` touched here:

- `requestedParams`: user-specified params, including advanced switches and external sequence producer settings.
- `appliedParams`: resolved params used for the active compression.
- `streamStage`: API stage for high-level streaming parameter mutability (`zcss_init` and beyond).
- `stage`: lower-level frame/block compression stage (`ZSTDcs_created`, `ZSTDcs_init`, `ZSTDcs_ongoing`, `ZSTDcs_ending`).
- `pledgedSrcSizePlusOne`: pledge sentinel where zero means unset; known sizes are stored plus one.
- `consumedSrcSize`, `producedCSize`, `isFirstBlock`.
- `workspace`: `ZSTD_cwksp` allocator owning tables, block states, buffers, sequence arrays, and optional LDM/external sequence storage.
- `blockState.prevCBlock` / `nextCBlock`: rolling entropy tables and repcode history.
- `blockState.matchState`: window, hash/chain/tag/hash3 tables, row hash salt, next update index, dict match state, loaded dictionary end, optimal parser state.
- `seqStore`: literals, sequences, LL/ML/OF code arrays, long-length markers.
- `externSeqStore`, `extSeqBuf`, `seqCollector`: external sequence input and generated sequence output plumbing.
- `ldmState`, `ldmSequences`, `maxNbLdmSequences`: long-distance matching state.
- `localDict`, `prefixDict`, `cdict`, `dictID`, `dictContentSize`.
- `inBuff`, `outBuff`, sizes and positions for streaming; full streaming transitions continue after this chunk.
- `xxhState` for optional frame checksum.

Key CDict state:

- `dictContent`, `dictContentSize`, `dictContentType`, `dictID`
- `workspace`, `customMem`, `entropyWorkspace`
- preloaded `matchState` and `cBlockState`
- `compressionLevel`, `useRowMatchFinder`, and DDS flag in `matchState`.

## Dependencies

Internal zstd dependencies included or called in this chunk:

- Common allocation/error/memory utilities: `allocations.h`, `zstd_deps.h`, `mem.h`, `error_private.h`, `bits.h`.
- Entropy/literal/sequence backends: `hist.h`, `fse.h`, `huf.h`, `zstd_compress_sequences.h`, `zstd_compress_literals.h`.
- Match finders and parsers: `zstd_fast.h`, `zstd_double_fast.h`, `zstd_lazy.h`, `zstd_opt.h`, row match finder helpers, dedicated dictionary search helpers.
- Long-distance matching: `zstd_ldm.h`.
- Superblock and pre-splitting: `zstd_compress_superblock.h`, `zstd_preSplit.h`.
- Core internal structs/macros from `zstd_compress_internal.h`.
- Optional multithreading under `ZSTD_MULTITHREAD`: `ZSTDMT_*` sizing/progression/flush hooks and worker parameter bounds.
- Optional tracing under `ZSTD_TRACE`.
- Optional sanitizer behavior via `ZSTD_MEMORY_SANITIZER`.

## Risks And Edge Cases

- Static contexts cannot allocate or resize. Loading a by-copy dictionary or selecting multithreaded workers on static contexts returns errors.
- Parameter update rules are stage-sensitive; many settings are only legal before compression begins. Incorrect caller ordering produces `stage_wrong`.
- `pledgedSrcSizePlusOne` relies on sentinel arithmetic; callers using `0` still hit transitional semantics in some APIs where zero means unknown.
- Workspace resizing frees and recreates the whole workspace, forcing index reset. Dirty/clean table state must remain correct for copy-from-CDict and MSAN poisoning semantics.
- Dictionary indexing is constrained by 32-bit indices, tagged short-cache bits, table sizes, and `ZSTD_CHUNKSIZE_MAX`; oversized dictionaries are truncated to suffixes or force clean resets.
- CDict attach vs copy depends on source size, dictionary size, attach preferences, force-window, and DDS. Misjudging this path affects performance and dictMatchState validity.
- Row match finder only applies to greedy/lazy/lazy2 and requires non-auto resolved state at allocation/compression time; several asserts depend on prior resolution.
- External sequence producer integration has strict requirements: non-empty source must produce sequences, block delimiters are appended if missing, sequence length sum must not exceed source size, and LDM combination is unsupported.
- Sequence collection mode expects compressible blocks; paths that would emit raw/uncompressible blocks report `sequenceProducer_failed`.
- Entropy reuse modes are subtle. Dictionaries with incomplete symbol coverage are downgraded to repeat-check; first-block offcode repeat modes are also downgraded after use.
- RLE emission avoids first-frame-block cases for compatibility with older CLI behavior.
- Block splitting and superblock paths must respect `ZSTD_compressBound()` despite intermediate expansions, so they fall back to raw blocks under several size/error conditions.
- Overflow correction rewrites table indices and invalidates loaded dictionaries and attached dict match states.
- `ZSTD_compressBlock_internal()` in raw block mode uses a different overflow correction path than frame mode, requiring caller block-size discipline.

## Unresolved Cross-Chunk References

- The remainder of streaming compression starts at/after the partial `ZSTD_initCStream_internal()` body and continues beyond line 5998. Buffer state transitions, `ZSTD_compressStream*()` logic, flush/end behavior, and stable buffer checks are not fully visible here.
- `ZSTD_compress2()` is called by `ZSTD_generateSequences()` and public one-shot paths but is defined after this chunk.
- External sequence transfer/validation has a forward declaration here; full definitions such as `ZSTD_validateSequence()`, `ZSTD_transferSequences_wBlockDelim()`, no-delimiter conversion, and sequence/literal compression APIs continue later.
- Compression level tables and final definitions of `ZSTD_getCParams_internal()` / `ZSTD_getParams_internal()` are declared and used here but defined after this chunk.
- Dedicated dictionary search parameter helpers are forward-declared and used here, with final definitions after this chunk.
- Multithreaded compression behavior is only represented by conditionals and calls to `ZSTDMT_*`; the actual MT implementation is outside this source chunk/file section.
