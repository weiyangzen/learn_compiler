# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_superblock.h

## Purpose
This header declares the internal superblock compression entry point used when zstd needs to split one source block into several compressed sub-blocks around a target compressed size.

## Important APIs/Data Structures
- `ZSTD_compressSuperBlock(ZSTD_CCtx* zc, void* dst, size_t dstCapacity, void const* src, size_t srcSize, unsigned lastBlock)` is the sole API.
- The signature shows that the operation is context-driven and mutates/consumes `ZSTD_CCtx` internal state.

## Control Flow
The header contains no executable logic. Its main control-flow role is defining a specialized alternative to standard block compression: higher layers call this function only when target compressed block sizing is enabled.

## Dependencies
- Includes `../zstd.h` for the `ZSTD_CCtx` type.
- Depends transitively on the internal `ZSTD_CCtx` layout from compression internals, even though that layout is not visible here.

## Integration Points
- Used by advanced/internal compression paths rather than public API consumers.
- Serves as the boundary between general block compression orchestration and the sub-block splitter implementation in `zstd_compress_superblock.c`.

## Risks
- The API leaks the fact that the function operates on mutable `ZSTD_CCtx` internals, so it cannot be treated as a pure formatting helper.
- Any change to its semantics must stay aligned with the block-state, entropy-table, and repcode expectations of the calling compressor.

## Test/Build Signals
- This header is tiny; the main validation is whether callers compile and link correctly against the implementation.
- Because it selects a special compression mode, runtime verification should ensure both ordinary block compression and superblock splitting remain wired correctly.
