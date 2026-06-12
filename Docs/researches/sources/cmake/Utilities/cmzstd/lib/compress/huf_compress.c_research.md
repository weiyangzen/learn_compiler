# Research: sources/cmake/Utilities/cmzstd/lib/compress/huf_compress.c

## Purpose
This file implements zstd’s Huffman compression backend. It covers Huffman table serialization and parsing, code-table construction from histograms, compressed-size estimation, single-stream and four-stream encoding, and the top-level heuristics for deciding whether to reuse an existing table, emit a new one, or skip compression.

## Important APIs/Data Structures
- Core local structures:
  - `nodeElt`: Huffman tree node storing `count`, `parent`, `byte`, and `nbBits`
  - `HUF_CompressWeightsWksp`
  - `HUF_WriteCTableWksp`
  - `rankPos`
  - `HUF_buildCTable_wksp_tables`
  - `HUF_CStream_t`
  - `HUF_compress_tables_t`
- Table and header helpers:
  - `HUF_readCTableHeader()`
  - `HUF_writeCTable_wksp()`
  - `HUF_readCTable()`
  - `HUF_getNbBitsFromCTable()`
  - `HUF_validateCTable()`
- Table construction and sizing:
  - `HUF_buildCTable_wksp()`
  - `HUF_estimateCompressedSize()`
  - `HUF_compressBound()`
  - `HUF_cardinality()`
  - `HUF_minTableLog()`
  - `HUF_optimalTableLog()`
- Encoding paths:
  - `HUF_compress1X_usingCTable()`
  - `HUF_compress4X_usingCTable()`
  - `HUF_compress1X_repeat()`
  - `HUF_compress4X_repeat()`

## Control Flow
- Weight-table compression for table headers:
  - `HUF_compressWeights()` counts symbol frequencies in Huffman weights, rejects noncompressible cases early, normalizes counts via FSE, writes an FSE NCount header, builds an FSE table, and FSE-compresses the weights.
  - `HUF_writeCTable_wksp()` converts canonical code lengths into weights, tries the FSE-compressed representation first, and falls back to raw 4-bit packed weights if that is smaller or simpler.
- Table parsing and reconstruction:
  - `HUF_readCTable()` decodes serialized weights, reconstructs per-rank starts, restores `nbBits`, then rebuilds canonical values for each symbol.
- Huffman tree construction:
  - `HUF_sort()` bucket-sorts symbols by descending count, using exact buckets for small counts and log2 buckets plus quicksort for larger ones.
  - `HUF_buildTree()` merges the sorted leaves into a parent tree and derives initial bit lengths.
  - `HUF_setMaxHeight()` enforces a target maximum code length by rebalancing rank costs when the raw tree is too deep.
  - `HUF_buildCTableFromTree()` converts tree bit lengths into a canonical CTable.
  - `HUF_buildCTable_wksp()` orchestrates those steps with caller-provided scratch memory.
- Bitstream encoding:
  - `HUF_initCStream()`, `HUF_addBits()`, merge helpers, and `HUF_closeCStream()` implement a custom two-container Huffman output stream.
  - `HUF_compress1X_usingCTable_internal_body()` chooses unroll and flush strategies based on `tableLog`, word size, and destination budget, then emits a single Huffman stream.
  - `HUF_compress4X_usingCTable_internal()` splits the input into four segments, compresses each independently, and writes a 6-byte jump table for the first three sizes.
- Top-level compression policy:
  - `HUF_compress_internal()` validates parameters, optionally samples suspected incompressible inputs, builds a histogram, checks or prefers a repeated table, chooses an optimal table log, constructs and serializes a new table if needed, and finally compresses using one or four streams.

## Dependencies
- Platform/common helpers: `zstd_deps.h`, `compiler.h`, `bitstream.h`, `error_private.h`, `bits.h`.
- Histogram counting: `hist.h`.
- FSE support for header compression: `../common/fse.h`.
- Huffman public/internal types: `../common/huf.h`.

## Integration Points
- This file depends directly on `hist.c` APIs for symbol counting and on `fse_compress.c` APIs to compress Huffman weight headers.
- It is one of zstd’s main literal-compression building blocks; callers outside this subset supply previous Huffman tables, repeat-state flags, workspaces, and destination buffers.
- `zstd_internal.h` constants such as BMI2 support and generic memory helpers influence the fast encoding paths indirectly through shared headers.

## Risks
- The implementation is highly optimized and heavily specialized around workspace layout, canonical Huffman invariants, and bitstream packing. Small edits can silently change format validity or performance.
- `HUF_setMaxHeight()` contains the hardest-to-reason-about rebalancing logic; it preserves canonical-tree cost constraints by manual rank bookkeeping and is a likely regression hotspot.
- Compression heuristics intentionally return `0` for uncompressible input, so callers must distinguish “not worth compressing” from hard errors.
- Stream-splitting in 4X mode depends on segment-size arithmetic and 16-bit jump-table limits.
- Several fast paths rely on architecture width and optional BMI2 dispatch, which makes portability testing important.

## Test/Build Signals
- Debug assertions check rank ordering, bucket bounds, code-length invariants, and bit-container usage.
- Good runtime coverage should include:
  - one-symbol and tiny inputs
  - incompressible samples that should early-return `0`
  - repeated-table reuse and validation paths
  - single-stream vs four-stream compression
  - header serialization/deserialization round trips through `HUF_writeCTable_wksp()` and `HUF_readCTable()`
- Build success across 32-bit and 64-bit targets is meaningful because unroll choices and flush assumptions differ by word size.
