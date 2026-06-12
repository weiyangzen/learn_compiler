# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_decompress_block.h

## Purpose
This header exposes the internal block-decompression contract shared by zstd decompression modules. It declares the main compressed-block entry point, the internal FSE-table builder used by dictionary and sequence-header code, and a small enum used to distinguish streaming versus non-streaming literal-buffer handling.

## Important APIs/data structures
- `streaming_operation`:
  - `not_streaming`
  - `is_streaming`
  This enum informs literal-buffer placement decisions during block decode.
- `ZSTD_decompressBlock_internal(ZSTD_DCtx*, void*, size_t, const void*, size_t, streaming_operation)`:
  the central internal API for decompressing one compressed block.
- `ZSTD_buildFSETable(...)`:
  shared utility for building `ZSTD_seqSymbol` decode tables from normalized counts.
- `ZSTD_decompressBlock_deprecated(...)`:
  compatibility definition that lets the implementation avoid deprecation warnings while still backing public older APIs.

## Control flow
- This header does not implement logic, but it defines the call boundary used by higher-level frame code in `zstd_decompress.c`.
- `streaming_operation` feeds directly into the implementation’s literal allocation path: non-streaming decode can place literal buffers after the current output block, while streaming mode must avoid overwriting extDict/history windows.
- `ZSTD_buildFSETable()` is called by sequence-header decoding and dictionary-entropy loading; callers are responsible for validating counts and workspace sizing before invoking it.

## Dependencies
- `../common/zstd_deps.h` for `size_t`.
- `../zstd.h` for public context declarations.
- `../common/zstd_internal.h` for block properties and shared zstd internals.
- `zstd_decompress_internal.h` for `ZSTD_seqSymbol` and workspace-size definitions.

## Integration points
- Included by `zstd_decompress.c` and `zstd_decompress_block.c`.
- Bridges public-facing decompression code with lower-level block and table-building logic.
- Its `ZSTD_buildFSETable()` declaration is also used when loading precomputed dictionary entropy into a `ZSTD_DCtx`.

## Risks
- Since this is an internal header, signature drift between declaration and implementation would break multiple decompression compilation units.
- The workspace contract for `ZSTD_buildFSETable()` is implicit but strict: callers must pass 4-byte-aligned storage of at least `ZSTD_BUILD_FSE_TABLE_WKSP_SIZE`.
- Mislabeling streaming versus non-streaming at the call site can produce subtle literal-buffer overlap bugs rather than obvious type errors.

## Test/build signals
- The header comments document invariants that downstream code must preserve, especially around `ZSTD_buildFSETable()` parameter validity and workspace sizing.
- There is an explicit note that some related prototypes are already published elsewhere, indicating this file exists to preserve internal linkage boundaries rather than public API expansion.
