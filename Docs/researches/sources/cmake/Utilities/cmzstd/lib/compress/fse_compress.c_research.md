# Research: sources/cmake/Utilities/cmzstd/lib/compress/fse_compress.c

## Purpose
This file implements the core compression-side pieces of FSE (Finite State Entropy) used by zstd. In this subset it covers three main jobs: building compression tables from normalized counts, serializing normalized counts into headers, and encoding symbol streams using the resulting table.

## Important APIs/Data Structures
- Table construction and serialization:
  - `FSE_buildCTable_wksp(...)`
  - `FSE_NCountWriteBound(...)`
  - `FSE_writeNCount(...)`
- Table-log selection and normalization:
  - `FSE_optimalTableLog_internal(...)`
  - `FSE_optimalTableLog(...)`
  - `FSE_normalizeCount(...)`
  - internal fallback `FSE_normalizeM2(...)`
- Special cases and encoding:
  - `FSE_buildCTable_rle(...)`
  - `FSE_compress_usingCTable(...)`
  - `FSE_compressBound(...)`

Key data structures are not declared locally but are central to the file:
- `FSE_CTable`
- `FSE_symbolCompressionTransform`
- `FSE_CState_t`
- `BIT_CStream_t`

## Control Flow
- `FSE_buildCTable_wksp()`:
  - validates workspace sizing and alignment
  - initializes table headers with `tableLog` and `maxSymbolValue`
  - computes cumulative symbol starts, handling `-1` as low-probability symbols moved to the high-threshold zone
  - spreads symbols across the table using either an unrolled fast path when there are no low-probability symbols or a general stepping loop otherwise
  - builds the next-state table and per-symbol transform table used by the encoder
- `FSE_writeNCount()` chooses between safe and assumed-safe header serialization based on available buffer size, then `FSE_writeNCount_generic()` bit-packs normalized counts using a compact run-length encoding for stretches of zeros.
- `FSE_optimalTableLog_internal()` clamps the requested table log between minimum representational needs and library bounds. `FSE_optimalTableLog()` is the usual wrapper with a fixed penalty factor.
- `FSE_normalizeCount()` performs the primary probability-to-table-weight conversion. When the largest symbol would absorb too much correction, it falls back to `FSE_normalizeM2()`, which redistributes weights more conservatively across low-probability and remaining symbols.
- `FSE_buildCTable_rle()` creates a degenerate table for one-symbol inputs.
- `FSE_compress_usingCTable_generic()` encodes the input backwards into a bitstream using two FSE states, static branch decisions based on container width, and alternating flushes for throughput. The public wrapper toggles a `fast` path when the destination budget is large enough.

## Dependencies
- Common support: `compiler.h`, `mem.h`, `debug.h`, `error_private.h`, `bits.h`, `bitstream.h`.
- Histogram backend: `hist.h`.
- FSE interface/types: `../common/fse.h`.
- Platform abstractions from `zstd_deps.h`, specifically memory helpers and `ZSTD_div64`.

## Integration Points
- `huf_compress.c` uses several APIs from this file to compress Huffman weight tables, notably `FSE_optimalTableLog()`, `FSE_normalizeCount()`, `FSE_writeNCount()`, `FSE_buildCTable_wksp()`, and `FSE_compress_usingCTable()`.
- The public zstd compressor uses these routines to emit FSE-coded sequences and headers outside this subset.
- Error returns from this file flow through the shared `ERR_isError` convention used across zstd.

## Risks
- Workspace contracts are strict; undersized scratch space returns errors and misalignment is asserted against.
- Many paths depend on carefully balanced normalization math. Incorrect changes can produce invalid tables rather than obvious crashes.
- `FSE_compress_usingCTable_generic()` is tuned around compile-time assumptions about bit-container size and table-log bounds; portability bugs here would be subtle and data-dependent.
- RLE and low-probability symbol handling are special cases that affect stream format compatibility.

## Test/Build Signals
- Debug assertions validate table-log ranges, cumulative totals, and that spread-symbol placement fills every position.
- FSE header round-trip tests should verify that `FSE_writeNCount()` output can be decoded by the matching reader elsewhere.
- Compression tests should cover single-symbol input, many-zero histograms, tiny destination buffers, and both safe and fast bitstream paths.
