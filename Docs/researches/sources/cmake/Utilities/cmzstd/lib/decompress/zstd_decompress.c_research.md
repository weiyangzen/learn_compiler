# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_decompress.c

## Purpose
This file is the top-level zstd decompression engine for frames and streams. It owns `ZSTD_DCtx` lifecycle, frame header parsing, dictionary selection and loading, one-shot decompression (`ZSTD_decompress*`), streaming decompression (`ZSTD_decompressStream`), decompression parameter handling, and the logic for skipping skippable or legacy frames. It delegates compressed-block payload decoding to `ZSTD_decompressBlock_internal()` in `zstd_decompress_block.c`.

## Important APIs/data structures
- `ZSTD_DCtx`: the decompression context defined in `zstd_decompress_internal.h`; this file initializes, resets, sizes, and frees it.
- Public entry points:
  - `ZSTD_decompress()`, `ZSTD_decompressDCtx()`, `ZSTD_decompress_usingDict()`, `ZSTD_decompress_usingDDict()`
  - `ZSTD_decompressContinue()` for exact-size incremental block/frame progression
  - `ZSTD_decompressStream()` and `ZSTD_decompressStream_simpleArgs()` for buffered streaming
  - `ZSTD_createDCtx*()`, `ZSTD_freeDCtx()`, `ZSTD_createDStream*()`, `ZSTD_freeDStream()`
  - `ZSTD_DCtx_setParameter()`, `ZSTD_DCtx_getParameter()`, `ZSTD_DCtx_reset()`
  - size/introspection helpers such as `ZSTD_getFrameHeader()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_decompressBound()`
- Internal dictionary multiplexing:
  - `ZSTD_DDictHashSet` plus `ZSTD_DDictHashSet_*` helpers maintain references to multiple prepared dictionaries keyed by frame `dictID`.
- Frame-state enums:
  - `ZSTD_dStage` drives exact-input decompression.
  - `ZSTD_dStreamStage` drives buffered streaming (`zdss_init`, `zdss_loadHeader`, `zdss_read`, `zdss_load`, `zdss_flush`).

## Control flow
- Context setup starts in `ZSTD_initDCtx_internal()`, which zeroes runtime state, sets default parameters, initializes dynamic BMI2 support, and clears dictionary references.
- One-shot decompression routes through `ZSTD_decompressDCtx()` to `ZSTD_decompress_usingDDict()`, then `ZSTD_decompressMultiFrame()`.
- `ZSTD_decompressMultiFrame()` loops over concatenated frames. It:
  - handles legacy frames when compiled in,
  - skips skippable frames,
  - reinitializes the context with either a raw dictionary or `DDict`,
  - calls `ZSTD_checkContinuity()` to keep prefix/extDict history coherent,
  - invokes `ZSTD_decompressFrame()` for each real frame.
- `ZSTD_decompressFrame()` parses the frame header, enforces max block size, iterates block headers, dispatches block types:
  - `bt_compressed` -> `ZSTD_decompressBlock_internal()`
  - `bt_raw` -> `ZSTD_copyRawBlock()`
  - `bt_rle` -> `ZSTD_setRleBlock()`
  - then verifies optional content size and checksum.
- Exact-size incremental decompression uses `ZSTD_decompressContinue()`. Its `dctx->stage` walks:
  - frame header size acquisition,
  - frame header decode,
  - block header decode,
  - block decode,
  - optional checksum,
  - skippable-header decode/skip.
  This API requires the caller to feed exactly `ZSTD_nextSrcSizeToDecompress()`.
- Buffered streaming uses `ZSTD_decompressStream()`. It layers a second state machine (`streamStage`) on top of `ZSTD_decompressContinue()`:
  - load enough header bytes,
  - opportunistically switch to a single-pass decode when the full frame and destination capacity are available,
  - allocate or resize internal input/output buffers based on frame window and block limits,
  - decode directly from caller input when possible or stage bytes into `inBuff`,
  - flush buffered output to the user buffer, including the “hostage byte” handling that delays final input consumption until output is fully flushed.

## Dependencies
- Common infrastructure: `zstd_deps.h`, `allocations.h`, `error_private.h`, `mem.h`, `bits.h`, `zstd_internal.h`.
- Entropy/checksum backends: `fse.h`, `huf.h`, `xxhash.h`.
- Internal decompression contracts: `zstd_decompress_internal.h`, `zstd_decompress_block.h`, `zstd_ddict.h`.
- Optional legacy support: `legacy/zstd_legacy.h` when `ZSTD_LEGACY_SUPPORT >= 1`.

## Integration points
- Block-level decompression is delegated to `ZSTD_decompressBlock_internal()` and relies on that file to consume literals/sequences and maintain history references.
- Dictionary integration has two modes:
  - raw dictionary bytes via `ZSTD_decompress_insertDictionary()`, which can parse digested entropy tables from a full zstd dictionary,
  - prebuilt `ZSTD_DDict` objects copied by `ZSTD_copyDDictParameters()`.
- Public streaming wrappers in the deprecated `zbuff_*` files call this file’s `ZSTD_*Stream` APIs directly.
- Caller-selected parameters such as stable output buffers, checksum skipping, multiple-ddict references, and max block/window sizes all take effect here before or during frame decode.

## Risks
- The code is state-machine heavy. Misuse of `ZSTD_decompressContinue()` with the wrong exact `srcSize` yields `srcSize_wrong`; callers must respect the API contract.
- Memory sizing is sensitive to frame-declared `windowSize` and block size. Large frames can trigger allocation failures or `frameParameter_windowTooLarge` if limits are too low.
- Stable-output mode is strict: once streaming begins, the output buffer identity and position must remain unchanged.
- Dictionary lifetime matters. Referenced `DDict` or by-reference dictionary data must outlive decompression.
- Multiple-ddict support is unavailable on static contexts and silently depends on frame `dictID` matching a registered dictionary.
- In-place decode has guarded overlap logic, but insufficient input/output spacing can still fail due to literal-buffer placement constraints.

## Test/build signals
- Build-time feature switches significantly change behavior: `ZSTD_HEAPMODE`, `ZSTD_LEGACY_SUPPORT`, `DYNAMIC_BMI2`, `ZSTD_TRACE`, and fuzzing macros.
- There are many defensive `RETURN_ERROR_IF()` guards around headers, checksums, window sizes, buffer stability, and progress stalls, suggesting this file is a primary corruption-validation boundary.
- Static assertions validate workspace layout assumptions for dictionary entropy loading.
- The streaming path includes explicit no-forward-progress detection (`ZSTD_NO_FORWARD_PROGRESS_MAX`), which is a signal that stalled I/O loops are a known integration hazard and likely covered by regression tests.
