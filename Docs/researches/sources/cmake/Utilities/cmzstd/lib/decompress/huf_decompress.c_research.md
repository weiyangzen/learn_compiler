# Research: sources/cmake/Utilities/cmzstd/lib/decompress/huf_decompress.c

## Purpose

This file implements Huffman decompression for the vendored zstd/FSE stack. It builds Huffman decode tables from compressed headers, supports both single-symbol (`X1`) and double-symbol (`X2`) decoding strategies, supports one-stream and four-stream decode formats, and selects between scalar fallback loops and optimized fast paths that depend on platform capabilities such as BMI2 and optional x86-64 assembly.

## Important APIs/Data Structures

- `DTableDesc` is the compact header copied into the front of a `HUF_DTable`. It records `maxTableLog`, `tableType`, and `tableLog`, which drive later decoder selection.
- `HUF_DecompressFastArgs` packages the four-stream fast-loop state: input pointers, output pointers, bit containers, the decode table pointer, and legal input/output bounds.
- `HUF_DEltX1` is the table entry type for single-symbol decoding. Each entry stores the output byte and the number of bits to consume.
- `HUF_DEltX2` is the table entry type for double-symbol decoding. Each entry stores a one- or two-byte sequence plus metadata about consumed bits and sequence length.
- Table-construction entry points are `HUF_readDTableX1_wksp()` and `HUF_readDTableX2_wksp()`.
- Main decode entry points are `HUF_decompress1X_DCtx_wksp()`, `HUF_decompress4X_hufOnly_wksp()`, `HUF_decompress1X_usingDTable()`, and `HUF_decompress4X_usingDTable()`.
- Internal helpers separate concerns into table reads, stream decoders, fast-loop setup, fallback decompression bodies, and algorithm selection through `HUF_selectDecoder()`.

## Control Flow

- Decompression begins with validation in the public-ish workspace entry points. They reject impossible size relationships, handle degenerate uncompressed and RLE cases, and then pick a decoder family.
- `HUF_selectDecoder()` chooses between `X1` and `X2` based on precomputed timing heuristics using destination size and compressed size. Compile-time overrides can force one family.
- For `X1`, `HUF_readDTableX1_wksp()` parses Huffman weights with `HUF_readStats_wksp()`, optionally rescales them to `HUF_DECODER_FAST_TABLELOG`, computes rank starts and symbol ordering, and fills the decode table with replicated entries sized for each symbol weight.
- For `X2`, `HUF_readDTableX2_wksp()` reads weights, sorts symbols by weight, builds rank tables for multiple consumed-bit depths, and populates a second-level decode table through `HUF_fillDTableX2()` and `HUF_fillDTableX2Level2()`.
- One-stream decode paths initialize a `BIT_DStream_t`, decode until the destination is filled, and then require `BIT_endOfDStream()` to confirm exact consumption.
- Four-stream decode paths expect a six-byte jump table at the start of the compressed payload. They split both input and output into four segments, decode the four bitstreams in lockstep, then finish each stream independently and require all four streams to end exactly.
- Fast decode begins in `HUF_DecompressFastArgs_init()`. It only enables when the platform is 64-bit little-endian, the output is large enough, the compressed format is large enough, and the table log matches `HUF_DECODER_FAST_TABLELOG`.
- If fast decode is enabled, either a C loop or an assembly loop runs (`HUF_decompress4X1_usingDTable_internal_fast_*` or `HUF_decompress4X2_usingDTable_internal_fast_*`). These loops aggressively unroll four-stream decoding using packed bit-container state, then fall back to normal stream decoding for the tail via `HUF_initRemainingDStream()`.
- If fast decode is unavailable or rejected, the implementation uses the fallback bodies `HUF_decompress4X1_usingDTable_internal_body()` or `HUF_decompress4X2_usingDTable_internal_body()`.

## Dependencies

- Core bitstream handling comes from `bitstream.h` through `BIT_initDStream()`, `BIT_lookBitsFast()`, `BIT_skipBits()`, `BIT_reloadDStream()`, and related helpers.
- Huffman/FSE metadata support comes from `fse.h` and `huf.h`, especially `HUF_readStats_wksp()` and table/workspace type declarations.
- Error creation and propagation use `error_private.h` and the shared `ERROR(...)`, `CHECK_F`, `FORWARD_IF_ERROR`, and `ERR_isError` utilities.
- Low-level platform and memory behavior depend on `zstd_deps.h`, `compiler.h`, `zstd_internal.h`, `bits.h`, and CPU feature macros such as `DYNAMIC_BMI2`, `BMI2_TARGET_ATTRIBUTE`, and `ZSTD_ENABLE_ASM_X86_64_BMI2`.
- The implementation assumes direct access to endian-aware helpers like `MEM_readLE16`, `MEM_readLEST`, `MEM_read64`, `MEM_write16`, and `MEM_write64`.

## Integration Points

- This file is the Huffman decoder used by zstd decompression internals; its decode-table readers and decompression entry points are consumed by broader block decompression code rather than by end users directly.
- Runtime flags passed into the entry points control BMI2 use, fast decode enablement, and assembly suppression, allowing higher layers or platform-detection code to choose safe execution paths.
- `HUF_DTable` layout compatibility matters across the codebase because the first machine word stores `DTableDesc` and the remainder stores strategy-specific table entries.
- The file supports both generic Huffman-only decode helpers and persistent decode contexts (`DCtx`) that can be reused by upstream decompression stages.

## Risks

- The fast paths are architecture-sensitive. They assume 64-bit little-endian execution and make narrow guarantees about safe overreads within bounded regions; mistakes here can become silent memory-safety bugs.
- Correctness relies on exact bitstream termination checks. If a decoder fills the output but does not end at the exact stream boundary, the code treats it as corruption.
- The four-stream format is especially sensitive to jump-table lengths and segment boundaries. Overflow checks such as `length4 > cSrcSize` and output partition checks protect against malformed input.
- Table construction is complex and highly optimized. Bugs in weight rescaling, rank calculations, or second-level table filling would corrupt all later decode operations while being hard to localize.
- Compile-time and runtime feature gates interact in nontrivial ways. A mismatch between BMI2 detection, assembly availability, and fast-loop eligibility could cause wrong-path execution or performance cliffs.

## Test/Build Signals

- This file contains many source-level validation signals: explicit corruption checks, end-of-stream assertions, static assertions on struct layout, and compile-time mutual exclusion for `HUF_FORCE_DECOMPRESS_X1` versus `HUF_FORCE_DECOMPRESS_X2`.
- Build output varies with `DYNAMIC_BMI2`, `ZSTD_ENABLE_ASM_X86_64_BMI2`, `HUF_DISABLE_FAST_DECODE`, and target architecture, so matrix testing across feature combinations is important.
- Workspace sizing is part of the API contract. `HUF_DECOMPRESS_WORKSPACE_SIZE` and the concrete workspace structs are direct build-time compatibility signals.
- Because the file handles degenerate raw-copy and RLE cases in the top-level entry points, decompression tests should include exact-size copies, single-byte RLE payloads, malformed jump tables, and corrupted trailing bits in addition to normal compressed samples.
