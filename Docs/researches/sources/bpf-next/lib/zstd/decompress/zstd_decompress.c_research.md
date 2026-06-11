# Research: sources/bpf-next/lib/zstd/decompress/zstd_decompress.c

Source group: `group-003993-91f0067642fd`
Grouped report: `Docs/researches/groups/group-003993-91f0067642fd_research.md`

## `sources/bpf-next/lib/zstd/decompress/zstd_decompress.c`
Purpose: main Zstd decompression engine. It handles one-shot and streaming decompression, frame/header parsing, skippable frames, dictionary loading/reference, block dispatch, decompression-context lifecycle, and multi-DDict selection.

Important symbols/configuration:
- Build/runtime knobs: `ZSTD_HEAPMODE`, `ZSTD_MAXWINDOWSIZE_DEFAULT`, `ZSTD_NO_FORWARD_PROGRESS_MAX`.
- DDict hashset support for `ZSTD_rmd_refMultipleDDicts`: `ZSTD_DDictHashSet_*()` functions implement open-addressed lookup/replace/resize.
- Context lifecycle: `ZSTD_initDCtx_internal()`, `ZSTD_createDCtx*()`, `ZSTD_freeDCtx()`, `ZSTD_DCtx_reset*()`.
- Frame parsing: `ZSTD_isFrame()`, `ZSTD_isSkippableFrame()`, `ZSTD_frameHeaderSize_internal()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_decodeFrameHeader()`.
- Size helpers: `ZSTD_findFrameCompressedSize()`, `ZSTD_findDecompressedSize()`, `ZSTD_decompressBound()`, `ZSTD_decompressionMargin()`.
- Block/frame decode: `ZSTD_decompressFrame()`, `ZSTD_decompressMultiFrame()`, `ZSTD_decompressContinue()`, `ZSTD_decompressStream()`.
- Dictionary ingestion: `ZSTD_loadDEntropy()`, `ZSTD_decompress_insertDictionary()`, `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`.
- Parameter API: `ZSTD_DCtx_{get,set}Parameter()`, `ZSTD_dParam_getBounds()`.

Dependencies:
- Core common headers for memory, errors, bit utilities, FSE/HUF.
- `xxhash` for frame checksum validation.
- Internal decompression/block headers: `zstd_decompress_internal.h`, `zstd_decompress_block.h`, `zstd_ddict.h`.

Integration role:
- Top-level decompressor orchestration layer above block and Huffman/FSE primitives.
- Owns state machine for synchronous/bufferless streaming (`ZSTDds_*` stages and `zdss_*` stream stages).
- Mediates between frame metadata, dictionary state, entropy tables, output buffering, and block decompression internals.

Risks:
- Multiple interacting state machines: frame/block parsing (`ZSTDds_*`) plus outer buffered-stream stages (`zdss_*`). Bugs here tend to be hard to reproduce.
- In-place decompression handling constrains `oBlockEnd`; correctness depends on avoiding literal-buffer overwrite of still-unread input.
- Multi-DDict selection only swaps dictionaries after header parse and only when enabled; partial configuration mismatches may look like `dictionary_wrong`.
- Stable-output-buffer mode (`ZSTD_bm_stable`) adds strict caller obligations checked across calls.
- Buffer resizing logic for streaming depends on frame header values and oversize heuristics; static contexts cannot participate in all dynamic features.

Study notes:
- Read flow for one-shot: `ZSTD_decompress()` -> `ZSTD_decompressDCtx()` -> `ZSTD_decompress_usingDDict()` -> `ZSTD_decompressMultiFrame()` -> `ZSTD_decompressFrame()`.
- Read flow for streaming: `ZSTD_decompressStream()` -> `ZSTD_decompressContinueStream()` -> `ZSTD_decompressContinue()`.
- `ZSTD_loadDEntropy()` is the key link back into `huf_decompress.c`/FSE code for full dictionaries.
- The file mixes public API, internal helpers, and memory-policy code; separating those mentally makes it much easier to study.
