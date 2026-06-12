# Research: sources/cmake/Utilities/cmzstd/lib/common/fse.h

## Purpose
`fse.h` is the public and semi-private contract for the Finite State Entropy codec embedded in `cmzstd`. It exposes the stable compression/decompression entry points, static-allocation sizing macros, and the inlined state-machine helpers used by higher-level codecs such as HUF and Zstandard block decoders.

## Important APIs/data structures
- Public version and utility APIs: `FSE_versionNumber()`, `FSE_compressBound()`, `FSE_isError()`, and `FSE_getErrorName()`.
- Compression-facing APIs: `FSE_optimalTableLog()`, `FSE_normalizeCount()`, `FSE_NCountWriteBound()`, `FSE_writeNCount()`, `FSE_buildCTable()`, and `FSE_compress_usingCTable()`.
- Decompression-facing APIs: `FSE_readNCount()`, `FSE_readNCount_bmi2()`, `FSE_buildDTable_wksp()`, and `FSE_decompress_wksp_bmi2()`.
- Static sizing macros: `FSE_CTABLE_SIZE_U32()`, `FSE_DTABLE_SIZE_U32()`, `FSE_BUILD_CTABLE_WORKSPACE_SIZE_U32()`, `FSE_BUILD_DTABLE_WKSP_SIZE_U32()`, and `FSE_DECOMPRESS_WKSP_SIZE_U32()`. These define workspace contracts that callers must satisfy before using the advanced API.
- Core state structures: `FSE_CState_t` for encoding and `FSE_DState_t` for decoding. They hold the current entropy state plus pointers into the prepared tables.
- Internal table metadata: `FSE_DTableHeader` and `FSE_decode_t`, which define the decoding table layout shared with `fse_decompress.c`.
- Repeat policy enum: `FSE_repeat` communicates whether a previous table may be reused safely.

## Control flow
- The top-level documented compression flow is: count symbol frequencies, normalize them to a power-of-two total, serialize normalized counts, build a compression table, then encode symbols through `FSE_encodeSymbol()` and flush with `FSE_flushCState()`.
- The documented decompression flow is the inverse: deserialize normalized counts, build a decoding table, initialize one or more `FSE_DState_t` objects from a `BIT_DStream_t`, then repeatedly call `FSE_decodeSymbol()` or `FSE_decodeSymbolFast()`.
- `FSE_initCState()` and `FSE_initCState2()` derive the initial encoder state by decoding the `FSE_CTable` header and symbol transforms.
- `FSE_encodeSymbol()` computes output bit count from the symbol transform, emits bits via `BIT_addBits()`, and transitions to the next state through the table.
- `FSE_initDState()`, `FSE_updateState()`, and `FSE_decodeSymbol()` mirror that process on the decode side by consuming bits and indexing `FSE_decode_t` entries.
- The header also documents the invariant that encoding/decoding operate in reverse order, which is critical for any caller mixing FSE symbols with raw bitfields.

## Dependencies
- `zstd_deps.h` provides `size_t`, `ptrdiff_t`, and platform abstraction used by the public declarations.
- When `FSE_STATIC_LINKING_ONLY` is enabled, the header depends on `bitstream.h` and on integer helpers from `mem.h` through the inlined implementation body.
- The inlined helpers assume `BIT_CStream_t`, `BIT_DStream_t`, `BIT_addBits()`, `BIT_flushBits()`, `BIT_readBits()`, and `BIT_readBitsFast()` semantics from the bitstream layer.

## Integration points
- `huf.h` includes this header and reuses FSE services for Huffman table serialization/deserialization and counting logic.
- `fse_decompress.c` shares `FSE_DTableHeader`, `FSE_decode_t`, workspace sizing macros, and the decode state helpers defined here.
- Any zstd block compressor/decompressor that wants reusable entropy tables or static allocation integrates through these interfaces rather than reproducing the codec internals.

## Risks
- The advanced APIs are workspace-size sensitive; incorrect use of `FSE_BUILD_*` or `FSE_DECOMPRESS_*` sizing macros can produce hard failures or memory corruption in downstream code.
- `FSE_decodeSymbolFast()` is explicitly unsafe when any symbol probability exceeds 50%; callers must respect the `fastMode` contract established while building the table.
- The reverse-order bitstream model is easy to misuse when combining FSE-coded symbols with auxiliary bitfields.
- Several declarations are only available under `FSE_STATIC_LINKING_ONLY`, so build configuration changes can silently alter what downstream code is allowed to call.

## Test/build signals
- The header contains multiple compile-time guards and assertions: `FSE_TABLELOG_ABSOLUTE_MAX`, `FSE_DEFAULT_MEMORY_USAGE <= FSE_MAX_MEMORY_USAGE`, and the `FSE_STATIC_ASSERT` usage in consumers.
- Public comments encode operational expectations such as minimum input buffer sizes, maximum symbol values, and workspace alignment requirements; these are the main contracts tests should validate.
- BMI2-aware entry points and visibility macros indicate that builds should exercise both baseline and optimized configurations.
