## `sources/mold/third-party/zstd/lib/compress/zstd_compress.c`

This chunk covers Zstd compression streaming, external sequence compression, compression parameter selection, and sequence producer registration. It is a late section of the compressor implementation, so many helpers/types are defined elsewhere.

Purpose:
- Implements public streaming APIs such as `ZSTD_initCStream*()`, `ZSTD_compressStream()`, `ZSTD_compressStream2()`, `ZSTD_flushStream()`, and `ZSTD_endStream()`.
- Implements compression from externally supplied sequences via `ZSTD_compressSequences()` and `ZSTD_compressSequencesAndLiterals()`.
- Provides compression-level parameter lookup through `ZSTD_getCParams()`, `ZSTD_getParams()`, `ZSTD_maxCLevel()`, `ZSTD_minCLevel()`, and `ZSTD_defaultCLevel()`.
- Registers external sequence producers with `ZSTD_registerSequenceProducer()` / `ZSTD_CCtxParams_registerSequenceProducer()`.

Important symbols and behavior:
- `ZSTD_compressStream_generic()` is the main single-thread streaming state machine. It switches on `zcs->streamStage` across `zcss_init`, `zcss_load`, and `zcss_flush`.
- `ZSTD_compressStream2()` is the central public streaming entry point. It validates buffers, performs transparent initialization, handles stable-buffer rules, delegates to multithreaded compression when enabled, otherwise calls `ZSTD_compressStream_generic()`.
- Stable buffer modes are tracked with `expectedInBuffer`, `expectedOutBufferSize`, and `stableIn_notConsumed`. `ZSTD_checkBufferStability()` enforces that callers preserve promised input/output buffers.
- `ZSTD_CCtx_init_compressStream2()` resolves requested parameters into applied parameters, initializes dictionaries, resolves block splitter/LDM/row match finder/external sequence validation/max block size/repcode search modes, and optionally initializes multithreaded compression.
- External sequence paths include:
  - `ZSTD_validateSequence()`
  - `ZSTD_finalizeOffBase()`
  - `ZSTD_transferSequences_wBlockDelim()`
  - `ZSTD_transferSequences_noDelim()`
  - `ZSTD_convertBlockSequences()`
  - `ZSTD_get1BlockSummary()`
- `convertSequences_noRepcodes()` has an AVX2 implementation under `defined(__AVX2__)` and a scalar fallback. It relies on exact ABI/layout assumptions for `ZSTD_Sequence` and `SeqDef`, guarded with `ZSTD_STATIC_ASSERT`.
- `ZSTD_get1BlockSummary()` also has an AVX2 variant under `defined(ZSTD_ARCH_X86_AVX2)` and a scalar fallback.

Dependencies visible in chunk:
- Zstd internal state/types/macros: `ZSTD_CCtx`, `ZSTD_CStream`, `ZSTD_CCtx_params`, `ZSTD_Sequence`, `SeqDef`, `BlockSummary`, `ZSTD_EndDirective`, `ZSTD_bufferMode_e`, `ZSTD_ParamSwitch_e`.
- Error/control macros: `FORWARD_IF_ERROR`, `RETURN_ERROR`, `RETURN_ERROR_IF`, `DEBUGLOG`, `UNLIKELY`, `ZSTD_STATIC_ASSERT`, `ZSTD_FALLTHROUGH`.
- Compression internals: `ZSTD_compressEnd_public()`, `ZSTD_compressContinue_public()`, `ZSTD_compressBegin_internal()`, `ZSTD_entropyCompressSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`.
- Memory/encoding helpers: `ZSTD_memcpy`, `ZSTD_memset`, `MEM_writeLE24`, `MEM_writeLE32`, `ZSTD_limitCopy`.
- Optional multithreading via `ZSTD_MULTITHREAD`, using `ZSTDMT_*`.
- Optional tracing via `ZSTD_TRACE`.
- Optional AVX2 intrinsics via `<immintrin.h>`.
- Compression level table comes from `#include "clevels.h"`.

Integration role:
- This chunk sits on the API boundary between callers and the lower-level Zstd block/entropy compressor.
- Streaming APIs normalize old initialization variants into the newer `ZSTD_compressStream2()` flow.
- External-sequence APIs allow callers or external match finders to provide precomputed LZ sequences, then reuse Zstd’s entropy/block writer.
- Parameter lookup functions connect public compression levels to internal `ZSTD_compressionParameters`.
- Sequence producer registration stores callback state in requested context params for later compression initialization.

Risks and sharp edges:
- Many APIs rely on exact context state transitions; calling compression before initialization returns `init_missing`.
- Stable input/output buffer modes are strict: changed pointers, positions, or available output size produce `stabilityCondition_notRespected`.
- Several legacy behaviors treat `pss == 0` as unknown source size for compatibility, with comments saying this may change.
- External sequences are heavily validated only when `validateSequences` is enabled. Some newer conversion paths explicitly disable validation for performance.
- Explicit block delimiter mode requires delimiter sequences with `offset == 0` and `matchLength == 0`; missing or malformed delimiters are input errors.
- `ZSTD_compressSequencesAndLiterals()` cannot emit uncompressed blocks, so incompressible sequence/literal input can fail with `cannotProduce_uncompressedBlock`.
- AVX2 code depends on struct sizes and field offsets; ABI/layout changes to `ZSTD_Sequence` or `SeqDef` would break vector conversion unless the static asserts catch them.
- Multithreaded mode rejects external sequence producers and disables MT for very small pledged source sizes.

Study notes:
- Follow `ZSTD_compressStream2()` first; it is the best entry point for understanding streaming behavior.
- Then read `ZSTD_CCtx_init_compressStream2()` to understand how requested params become applied params.
- For external sequence support, compare delimiter and no-delimiter paths: `ZSTD_transferSequences_wBlockDelim()` preserves caller-defined block boundaries, while `ZSTD_transferSequences_noDelim()` may split or adjust sequences to fit block sizes.
- For binary/tooling relevance, inspect the AVX2 blocks and their `ZSTD_STATIC_ASSERT`s, because they encode assumptions about public/internal struct layout and vectorized stores.
