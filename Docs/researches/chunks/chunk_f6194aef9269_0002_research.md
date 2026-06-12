# Chunk Research: chunk_f6194aef9269_0002

Source path: `sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress.c`
Line range: 5999-7843

## Overview

This chunk covers the middle/later compression API implementation in the bundled zstd compressor. It starts inside the tail of a preceding streaming initialization function, then defines legacy `ZSTD_initCStream*()` entry points, the main `ZSTD_compressStream2()` streaming path, stable-buffer checks, multithread delegation, external-sequence compression APIs, sequence conversion helpers including AVX2 fast paths, flush/end helpers, predefined compression-level lookup, and external sequence producer registration.

The chunk is stateful code centered on `ZSTD_CCtx`/`ZSTD_CStream`. Most APIs mutate `requestedParams`, `appliedParams`, stream staging fields, sequence stores, repcodes, entropy state, and dictionary references. Error handling consistently uses zstd's `RETURN_ERROR*` and `FORWARD_IF_ERROR` conventions.

## APIs

- `ZSTD_initCStream_usingCDict_advanced()`, `ZSTD_initCStream_usingCDict()`, `ZSTD_initCStream_advanced()`, `ZSTD_initCStream_usingDict()`, `ZSTD_initCStream_srcSize()`, and `ZSTD_initCStream()` reset a stream session, set pledged source size or compression level where relevant, install frame parameters, reference a `ZSTD_CDict`, or load a raw dictionary. Lines 5999-6084 include both full function definitions and the tail of a previous init helper.
- `ZSTD_compressStream()` wraps `ZSTD_compressStream2(..., ZSTD_e_continue)` and returns a single-thread or multithread next-input hint.
- `ZSTD_compressStream2()` is the main public streaming API for continue/flush/end directives. It performs transparent initialization when `streamStage == zcss_init`, validates buffer positions and stable-buffer promises, dispatches to multithread or single-thread compression, updates expected stable buffers, and returns minimum remaining flush bytes.
- `ZSTD_compressStream2_simpleArgs()` adapts pointer/size/position arguments to `ZSTD_outBuffer` and `ZSTD_inBuffer`.
- `ZSTD_compress2()` implements one-shot compression through `ZSTD_compressStream2_simpleArgs()` with requested input/output buffer modes temporarily forced to `ZSTD_bm_stable`.
- `ZSTD_compressSequences()` writes a complete zstd frame from externally supplied `ZSTD_Sequence` records plus the original source buffer, optionally including frame checksum.
- `ZSTD_convertBlockSequences()` converts a block of explicit-delimiter public `ZSTD_Sequence` records into internal `SeqDef` storage and updates repcodes.
- `ZSTD_get1BlockSummary()` scans sequences up to an end-of-block delimiter and returns `BlockSummary`; it has AVX2 and scalar implementations.
- `ZSTD_compressSequencesAndLiterals()` writes a complete zstd frame from external sequences plus a separate literals buffer. It only supports explicit block delimiters and rejects checksum and sequence-validation modes.
- `ZSTD_flushStream()` and `ZSTD_endStream()` are legacy stream finalization wrappers over `ZSTD_compressStream2()` with `ZSTD_e_flush` and `ZSTD_e_end`.
- `ZSTD_maxCLevel()`, `ZSTD_minCLevel()`, `ZSTD_defaultCLevel()`, `ZSTD_getCParams()`, and `ZSTD_getParams()` expose compression-level and parameter selection helpers backed by `clevels.h`.
- `ZSTD_registerSequenceProducer()` and `ZSTD_CCtxParams_registerSequenceProducer()` register or clear an external sequence producer callback and state pointer.

Private helpers in this chunk include `ZSTD_nextInputSizeHint()`, `ZSTD_nextInputSizeHint_MTorST()`, `ZSTD_compressStream_generic()`, `ZSTD_setBufferExpectations()`, `ZSTD_checkBufferStability()`, `ZSTD_CCtx_init_compressStream2()`, `ZSTD_validateSequence()`, `ZSTD_finalizeOffBase()`, sequence copier variants for explicit/no block delimiters, block-size discovery helpers, sequence compression internals, `convertSequences_noRepcodes()`, `inBuffer_forEndFlush()`, dedicated dictionary search helpers, and internal compression parameter selection.

## Control Flow

Streaming setup flows from legacy init wrappers into `ZSTD_CCtx_reset()`, `ZSTD_CCtx_setPledgedSrcSize()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtx_refCDict()`, or `ZSTD_CCtx_loadDictionary()`. `ZSTD_compressStream2()` can also perform transparent initialization on first compression call by calling `ZSTD_CCtx_init_compressStream2()`.

`ZSTD_CCtx_init_compressStream2()` snapshots requested params and prefix dictionary, initializes any local dictionary, clears the one-shot prefix dictionary, derives final compression parameters from pledged size and dictionary size, resolves auto modes, and then either:

- creates/initializes a `ZSTDMT_CCtx` and sets multithread state when `ZSTD_MULTITHREAD` is enabled and `nbWorkers > 0`, or
- calls `ZSTD_compressBegin_internal()` for single-thread compression and initializes input/output buffer staging fields.

`ZSTD_compressStream_generic()` is a stream-stage state machine over `zcss_init`, `zcss_load`, and `zcss_flush`. In load stage it may shortcut an end operation directly into the caller output buffer, otherwise it fills `inBuff` in buffered mode or uses the caller's stable input directly. It compresses a block with `ZSTD_compressContinue_public()` or `ZSTD_compressEnd_public()`, either directly into the output buffer or into `outBuff`; if `outBuff` is used, the function falls through to flush stage and drains it with `ZSTD_limitCopy()`. End-of-frame resets the session.

`ZSTD_compressStream2()` adds public API policy around the generic worker. In early stable-input mode, if a continue call has less than one block, it pretends the bytes were consumed, stores the expected input buffer, accumulates `stableIn_notConsumed`, and delays full initialization for better parameter adaptation. In multithread mode, it loops on `ZSTDMT_compressStream_generic()` until required progress is made or flushing completes.

External sequence compression has two variants. `ZSTD_compressSequences()` uses original source bytes, so tiny or incompressible blocks can be emitted as raw/RLE blocks. It chooses a sequence copier based on `blockDelimiters`, transfers sequences into `seqStore`, entropy-compresses the store, then writes compressed, raw, or RLE block headers and payloads. `ZSTD_compressSequencesAndLiterals()` has no original source buffer, so it splits by explicit sequence delimiters and errors if the generated compressed block would need to fall back to raw output.

Sequence transfer has two control-flow modes. Explicit delimiter mode scans until a sequence with `offset == 0` and `matchLength == 0`, copies the delimiter's final literals, and verifies the block size. No-delimiter mode consumes up to a target block size, may split or avoid splitting a match around block boundaries, records partial position in `ZSTD_SequencePosition`, and stores leftover bytes as last literals.

Parameter lookup computes a row-size class from source size, dictionary size, and dictionary attach/create mode, clamps or maps compression levels to a row in `ZSTD_defaultCParameters`, applies negative-level acceleration through `targetLength`, and refines parameters via `ZSTD_adjustCParams_internal()`.

## State

- `ZSTD_CCtx` stream state fields managed here include `streamStage`, `frameEnded`, `pledgedSrcSizePlusOne`, `stableIn_notConsumed`, `expectedInBuffer`, `expectedOutBufferSize`, `inBuffPos`, `inBuffTarget`, `inToCompress`, `outBuffContentSize`, and `outBuffFlushedSize`.
- `requestedParams` are user-facing pending parameters. `appliedParams` become the resolved parameters after initialization and drive buffer mode, worker count, block delimiters, checksum, validation, max block size, external repcode search, and compression strategy.
- Dictionary state is split across `prefixDict`, `cdict`, and `localDict`. Prefix dictionaries are cleared after initialization because they are single-use. A non-local `cdict` can override requested compression level.
- Multithread state uses `mtctx`, `consumedSrcSize`, `producedCSize`, `cParamsChanged`, and optional trace context. The chunk creates `mtctx` lazily and resets the CCtx session when MT compression finishes or errors.
- Sequence paths mutate `seqStore`, `seqStore.sequencesStart`, `seqStore.sequences`, `seqStore.longLengthType`, `seqStore.longLengthPos`, `seqStore.maxNbSeq`, `blockState.prevCBlock`, `blockState.nextCBlock`, entropy repeat modes, and repcode arrays.
- `ZSTD_SequencePosition` tracks external sequence parsing with `idx`, `posInSequence`, and `posInSrc`.
- Frame output state includes frame headers, block headers written with `MEM_writeLE24()`/`MEM_writeLE32()`, optional checksum state in `xxhState`, `dictID`, `dictContentSize`, and `isFirstBlock`.
- External sequence producer registration stores `extSeqProdFunc` and `extSeqProdState` in `ZSTD_CCtx_params`, clearing both when no function is provided.

## Dependencies

- The chunk depends on zstd internal types and helpers: `ZSTD_CCtx`, `ZSTD_CStream`, `ZSTD_CCtx_params`, `ZSTD_prefixDict`, `ZSTD_CDict`, `ZSTD_Sequence`, `SeqDef`, `BlockSummary`, `Repcodes_t`, `ZSTD_SequencePosition`, `ZSTD_outBuffer`, `ZSTD_inBuffer`, `ZSTD_EndDirective`, and many enum values for stages, buffer modes, block types, parameter switches, and strategies.
- Compression and stream execution depend on helpers defined elsewhere in this file or adjacent zstd sources, including `ZSTD_CCtx_reset()`, `ZSTD_CCtx_setPledgedSrcSize()`, `ZSTD_checkCParams()`, `ZSTD_CCtxParams_setZstdParams()`, `ZSTD_CCtx_loadDictionary()`, `ZSTD_CCtx_refCDict()`, `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_public()`, `ZSTD_compressEnd_public()`, `ZSTD_limitCopy()`, and `ZSTD_compressBound()`.
- Multithreading depends on `ZSTD_MULTITHREAD` and `ZSTDMT_createCCtx_advanced()`, `ZSTDMT_initCStream_internal()`, `ZSTDMT_compressStream_generic()`, `ZSTDMT_nextInputSizeHint()`, and `ZSTDMT_updateCParams_whileCompressing()`.
- External sequence output depends on sequence-store and entropy helpers such as `ZSTD_resetSeqStore()`, `ZSTD_storeSeq()`, `ZSTD_storeSeqOnly()`, `ZSTD_storeLastLiterals()`, `ZSTD_updateRep()`, `ZSTD_entropyCompressSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, `ZSTD_maybeRLE()`, `ZSTD_isRLE()`, and `ZSTD_blockState_confirmRepcodesAndEntropyTables()`.
- Parameter logic depends on `clevels.h`, `ZSTD_defaultCParameters`, `ZSTD_adjustCParams_internal()`, `ZSTD_getCParamsFromCCtxParams()`, `ZSTD_getCParamMode()`, and resolver helpers for block splitter, LDM, row match finder, sequence validation, max block size, and external repcode search.
- Optional AVX2 paths depend on `<immintrin.h>` and intrinsics such as `_mm256_loadu_si256`, `_mm256_add_epi32`, `_mm256_shuffle_epi8`, `_mm256_permute4x64_epi64`, `_mm256_movemask_epi8`, `_mm256_store_si256`, and `_mm_storeu_si128`.
- Frame checksum depends on `XXH64_update()` and `XXH64_digest()`.

## Risks

- The chunk starts inside an unfinished function body at line 5999, so reconstructing API boundaries from this chunk alone can miss the name and earlier branch logic of that function.
- Stable input/output modes rely on callers preserving source pointer, input position, and remaining output capacity across calls. Violations return `stabilityCondition_notRespected`, but several invariants are debug `assert()` only.
- `ZSTD_compressStream_generic()` adjusts `input->pos` backward for `stableIn_notConsumed` and later rewrites positions from pointer arithmetic. Any caller or wrapper that mutates positions unexpectedly can break stable-buffer accounting.
- `ZSTD_compress2()` temporarily modifies requested buffer modes and restores them after the compression call. If future edits introduce early returns before restoration, requested context state could leak across calls.
- Multithread mode is conditionally compiled and has different progress semantics from single-thread mode. It rejects external sequence producers with workers, disables workers for very small pledged sizes, and returns only a minimum flush estimate in `ZSTD_endStream()`.
- External sequence APIs trust strict sequence/source consistency. Invalid delimiters, oversized offsets, too-small match lengths, missing block delimiters, sequence counts exceeding `seqStore.maxNbSeq`, mismatched block sizes, or mismatched literal/source totals all become hard errors.
- No-delimiter sequence splitting is subtle: it adjusts `endPosInSequence`, `bytesAdjustment`, and partial sequence state to avoid producing invalid short matches. Boundary changes here can corrupt block partitioning or repcode state.
- AVX2 sequence conversion and block summary paths assume exact public/internal struct layout with `ZSTD_STATIC_ASSERT()`. Any type layout change must update both vector and scalar paths.
- `ZSTD_compressSequencesAndLiterals()` cannot emit raw fallback blocks because it lacks original source bytes; data that compresses poorly returns `cannotProduce_uncompressedBlock` instead of producing a valid but larger frame.
- Some size arithmetic uses `size_t`, `U32`, and `U64` conversions around block sizes, sequence lengths, and positions. The code has checks and asserts, but edits must preserve overflow and bounds assumptions.

## Unresolved Cross-Chunk References

- Lines before 5999 contain the beginning of the function whose tail appears at this chunk start, including its signature and the branch that reaches the visible `else`.
- Definitions of `ZSTD_CCtx`, stream stage enum values, parameter structs, sequence store layout, block state layout, and many constants/macros are outside this chunk.
- Implementations of most called helpers are outside this line range, including reset/init, dictionary handling, entropy compression, raw/RLE block emitters, MT worker internals, parameter adjustment, and frame header writing.
- The chunk includes `#include "clevels.h"` but the compression-level tables themselves are not visible here.
- The file continues after line 7843, so any later APIs that use the registered sequence producer or dedicated dictionary search helpers are outside this chunk.
