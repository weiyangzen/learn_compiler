## `sources/bpf-next/lib/zstd/decompress/huf_decompress.c`
Purpose: core Huffman decode backend used by Zstd decompression. It builds decode tables from compressed Huffman stats, then decodes either 1 stream or 4 interleaved streams, with two table formats: `X1` (single-symbol entries) and `X2` (double-symbol entries).

Important symbols/configuration:
- `HUF_DECODER_FAST_TABLELOG 11`: fast-path requires this table log.
- Feature switches: `HUF_ENABLE_FAST_DECODE`, `HUF_FORCE_DECOMPRESS_X1`, `HUF_FORCE_DECOMPRESS_X2`, `DYNAMIC_BMI2`, `ZSTD_ENABLE_ASM_X86_64_BMI2`.
- `DTableDesc`: packed header read from `HUF_DTable`; controls `maxTableLog`, `tableType`, `tableLog`.
- Fast-path plumbing: `HUF_DecompressFastArgs`, `HUF_DecompressFastArgs_init()`, `HUF_initRemainingDStream()`, `HUF_DGEN()` BMI2 wrapper generator.
- X1 table/data path: `HUF_DEltX1`, `HUF_readDTableX1_wksp()`, `HUF_decodeStreamX1()`, `HUF_decompress{1,4}X1_*`.
- X2 table/data path: `HUF_DEltX2`, `HUF_readDTableX2_wksp()`, `HUF_fillDTableX2*()`, `HUF_decodeStreamX2()`, `HUF_decompress{1,4}X2_*`.
- Algorithm selector: `HUF_selectDecoder()` estimates X1 vs X2 from `(dstSize, cSrcSize)`.

Dependencies:
- Bitstream/FSE/HUF/Zstd internals from `../common/*`.
- Low-level endianness and word-size assumptions via `mem.h`, `bits.h`.
- Optional BMI2/ASM entry points for x86-64 fast loops.

Integration role:
- Supplies the Huffman stage used by literal decoding and dictionary entropy loading.
- Exposes workspace-based entry points (`*_wksp`) that higher-level decompression code can call without heap allocation.
- Supports both “read table from compressed source” and “use prebuilt `HUF_DTable`” flows.

Risks:
- Fast loops assume 64-bit little-endian and exact table log; otherwise they silently fall back. Portability mistakes here would be subtle.
- Many corruption checks depend on pointer/order invariants across 4 streams; off-by-one issues would become memory-safety bugs.
- `X2` path is materially more complex than `X1`, especially second-level table filling and partial-last-symbol handling.
- Performance-sensitive manual unrolling and target-attribute dispatch complicate debugging and ABI/compiler behavior.

Study notes:
- Read in this order: `HUF_selectDecoder()` -> `HUF_decompress4X_usingDTable()` -> chosen `*_internal()` -> fallback body vs fast loop.
- For table construction, compare `HUF_readDTableX1_wksp()` and `HUF_readDTableX2_wksp()`; both start from `HUF_readStats_wksp()`, then diverge in table layout.
- The fast path is a bounded bulk decoder, then finishes each stream with the generic `BIT_DStream_t` decoder.

## `sources/bpf-next/lib/zstd/decompress/zstd_ddict.c`
Purpose: owns the decompression dictionary object (`ZSTD_DDict`) and all logic that parses, stores, and transfers pre-digested dictionary state into a decompression context.

Important symbols/configuration:
- `struct ZSTD_DDict_s`: stores raw/copied dictionary bytes, size, parsed entropy tables, `dictID`, presence flag, and allocator.
- Accessors: `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_getDictID_fromDDict()`.
- Initialization path: `ZSTD_initDDict_internal()` plus `ZSTD_loadEntropy_intoDDict()`.
- Constructors: `ZSTD_createDDict_advanced()`, `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, `ZSTD_initStaticDDict()`.
- Destruction/sizing: `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`.
- Context transfer: `ZSTD_copyDDictParameters()` installs prefix/dictionary window pointers and entropy tables into `ZSTD_DCtx`.

Dependencies:
- Memory allocation helpers, low-level memory ops, CPU/HUF/FSE types, and `zstd_decompress_internal.h`.
- Uses `ZSTD_loadDEntropy()` from decompression code to parse entropy tables out of full dictionaries.

Integration role:
- Precomputes reusable decompression dictionary state so per-frame startup can avoid reparsing.
- Supports by-copy, by-reference, and static-buffer variants, which matters for kernel-style environments and caller lifetime constraints.
- `ZSTD_copyDDictParameters()` is the bridge from stored dictionary metadata to active decode context state.

Risks:
- By-reference dictionaries require caller-managed lifetime; misuse will leave dangling pointers in `ZSTD_DDict` and later `ZSTD_DCtx`.
- `dictContentType` changes validation behavior: `fullDict` rejects non-conformant content, while auto/raw modes may accept it as plain prefix bytes.
- Static initialization relies on alignment and exact workspace sizing.

Study notes:
- The essential split is “raw content dictionary” vs “full zstd dictionary with entropy tables.”
- `entropy.hufTable[0]` is preseeded before parsing; that initialization is easy to miss but required for valid HUF table state.
- `ZSTD_copyDDictParameters()` shows exactly which `ZSTD_DCtx` fields a dictionary influences.

## `sources/bpf-next/lib/zstd/decompress/zstd_ddict.h`
Purpose: internal header for decompression-dictionary support, exposing helpers beyond the public `linux/zstd.h` API.

Important symbols/configuration:
- Declares `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, and `ZSTD_copyDDictParameters()`.
- Includes `linux/zstd.h` for public `ZSTD_DDict` declarations and public-facing prototypes.
- Uses `../common/zstd_deps.h` for basic types.

Dependencies:
- Depends on the public zstd header for opaque types and on internal decompression context definitions being visible where `ZSTD_copyDDictParameters()` is used.

Integration role:
- Minimal bridge between the internal decompressor and the DDict implementation in `zstd_ddict.c`.
- Keeps most DDict internals private while still letting decompression code read dictionary bytes/size and copy prepared parameters.

Risks:
- Header is intentionally thin; callers still need the right internal context types in scope.
- Comment notes that many related functions are declared elsewhere, so navigation requires checking both this header and `linux/zstd.h`.

Study notes:
- Treat this as an internal supplement, not the main API surface.
- The only behaviorally important declaration here is `ZSTD_copyDDictParameters()`.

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
