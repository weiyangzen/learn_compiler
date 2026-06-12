# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_literals.c

## Purpose
This file implements literal-block emission for compression. It handles raw literals, RLE literals, and Huffman-compressed literals, including table reuse heuristics and literal-block header encoding.

## Important APIs/Data Structures
- `ZSTD_noCompressLiterals()` emits an uncompressed literals section with the proper variable-width header.
- `ZSTD_compressRleLiteralsBlock()` emits a run-length encoded literals section when all bytes are identical.
- `ZSTD_compressLiterals()` is the main entry point. It selects raw vs RLE vs Huffman coding, copies/reuses Huffman tables, and writes the compressed literals header.
- `ZSTD_hufCTables_t` from the internal header carries the current and next Huffman tables plus repeat mode.
- Internal helpers `allBytesIdentical()` and `ZSTD_minLiteralsToCompress()` drive special cases and fast-path heuristics.

## Control Flow
- `ZSTD_compressLiterals()` starts by cloning `prevHuf` into `nextHuf`, so the optimistic default is table reuse.
- It immediately falls back to `ZSTD_noCompressLiterals()` if literal compression is disabled or if the literal payload is below a strategy-dependent threshold.
- Otherwise it computes Huffman flags from strategy, BMI2 availability, uncompressibility suspicion, and repeat-mode preference, then calls either `HUF_compress1X_repeat()` or `HUF_compress4X_repeat()`.
- If compression fails, is too large relative to `ZSTD_minGain()`, or produces an ambiguous single-byte result that is actually a single-symbol alphabet, the function falls back to raw or RLE output.
- On successful compression it adjusts `nextHuf->repeatMode`, writes a 3/4/5-byte literals header, and returns header plus payload size.

## Dependencies
- Includes only `zstd_compress_literals.h`, which in turn brings in the broader compression internals.
- Relies on Huffman APIs (`HUF_compress1X_repeat`, `HUF_compress4X_repeat`) and common helpers/macros such as `MEM_writeLE*`, `ZSTD_memcpy`, `DEBUGLOG`, `ERR_isError`, and format enums like `set_basic`, `set_rle`, `set_repeat`, `set_compressed`.

## Integration Points
- Used by block compression paths that need to serialize the literals section for a standard compressed block.
- Superblock logic reuses the raw/RLE functions and mirrors much of the same header logic in sub-block form.
- The repeat-mode update feeds directly into subsequent blocks, enabling treeless/repeat Huffman coding when a prior table remains valid.

## Risks
- The header-size decision is tied to `srcSize`, so callers must provide accurate literal lengths; mismatches would corrupt the block format.
- The “compressed size equals 1 byte” case is subtle. The explicit `allBytesIdentical()` check prevents misclassifying a true one-byte compressed stream as RLE, but it is easy to regress.
- Compression ratio heuristics (`ZSTD_minLiteralsToCompress()`, `ZSTD_minGain()`, repeat preference) bias performance and format choice; small changes here can have wide compression-ratio and CPU-cost effects.
- The function assumes the entropy workspace alignment/size contract documented in the header; violating it would fail in lower Huffman code.

## Test/Build Signals
- Debug-only hex dump support (`showHexa`) and multiple `DEBUGLOG` levels suggest heavy trace-based diagnosis.
- Uses assertions for invariants like RLE preconditions and header-size cases.
- The BMI2 flag path and `HUF_repeat` handling imply performance-sensitive behavior that should be covered by architecture/build-matrix testing, even though this file contains no standalone tests.
