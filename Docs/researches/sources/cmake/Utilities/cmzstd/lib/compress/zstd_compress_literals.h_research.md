# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_literals.h

## Purpose
This header exposes the internal literals-compression API used by other compression modules. It is a narrow interface layer over the literal encoder implementation.

## Important APIs/Data Structures
- `ZSTD_noCompressLiterals()` declares the raw literals emitter.
- `ZSTD_compressRleLiteralsBlock()` declares the RLE literals emitter and documents its preconditions.
- `ZSTD_compressLiterals()` declares the main literal compressor, including workspace, Huffman-table, strategy, and CPU-feature parameters.
- By including `zstd_compress_internal.h`, the header also binds callers to `ZSTD_hufCTables_t` and `ZSTD_minGain()` semantics.

## Control Flow
This file contains declarations rather than executable control flow. Its main role in control flow is constraining how callers invoke the implementation:
- callers provide aligned entropy workspace and sufficient workspace size;
- callers pass previous and next Huffman table state for repeat-mode reuse;
- callers select behavior with `strategy`, `disableLiteralCompression`, `suspectUncompressible`, and `bmi2`.

## Dependencies
- Includes `zstd_compress_internal.h`.
- Inherits dependencies on the shared compression enums, Huffman table structures, and low-level constants declared there.

## Integration Points
- Included by compression code that needs literal serialization, especially block and superblock emitters.
- The documented workspace contract is part of the integration boundary with entropy code.
- The previous/next Huffman table parameters make this header a state handoff point between consecutive block encoders.

## Risks
- Because this is an internal header, its API is tightly coupled to implementation details like `ZSTD_hufCTables_t` and `bmi2`; changing signatures has wide ripple effects across `lib/compress`.
- The workspace alignment/size requirements are only documented here, not enforced by the type system.
- The header’s comment-level preconditions for `ZSTD_compressRleLiteralsBlock()` matter: callers that skip the identical-byte check invoke undefined behavior relative to the function contract.

## Test/Build Signals
- The small API surface and embedded contract comments indicate this file is validated indirectly by downstream compilation and the runtime behavior of block compression.
- Any signature drift will surface immediately as compile failures in the compression modules that include this header.
