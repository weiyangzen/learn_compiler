# Research: sources/cmake/Utilities/cmbzip2/compress.c

## Purpose
This file implements the bzip2 back end after block sorting. It converts a sorted block into the final bitstream by building move-to-front values, run-length encoding MTF zeros, selecting Huffman tables, and serializing headers, tables, and block payload bits.

## Important APIs/Data Structures
The exported entry points are `BZ2_bsInitWrite` and `BZ2_compressBlock`. Internally, the important helpers are `bsW`, `bsPutUInt32`, `bsPutUChar`, `generateMTFValues`, and `sendMTFValues`. All of them operate on `EState`, especially the aliased buffers `ptr`, `block`, `mtfv`, and `zbits`, and the Huffman-related arrays `len`, `code`, `rfreq`, `selector`, and `selectorMtf`.

## Control Flow
The first stage is bitstream setup: `BZ2_bsInitWrite` zeros the bit accumulator, `bsW` packs bits into `bsBuff`, and `bsFinishWrite` flushes remaining bytes. `generateMTFValues` then derives the symbol map, converts sorted block positions into MTF codes, and encodes repeated zero runs as alternating `BZ_RUNA` / `BZ_RUNB` symbols plus an `EOB` marker.

`sendMTFValues` is the main optimizer/serializer. It chooses between 2 and 6 Huffman groups based on `nMTF`, seeds initial cost bands, iteratively gathers per-group symbol frequencies, rebuilds code lengths with `BZ2_hbMakeCodeLengths`, MTF-encodes the selector sequence, assigns canonical codes with `BZ2_hbAssignCodes`, and then writes mapping tables, selector stream, code-length deltas, and the actual coded block data. It contains fast paths specialized for the common `nGroups == 6` and `group size == 50` case.

`BZ2_compressBlock` wraps the block payload with stream headers, per-block magic bytes, CRC, non-randomized flag, and the final trailer/combined CRC for the last block.

## Dependencies
This file includes `bzlib_private.h` and depends on `BZ2_blockSort`, `BZ2_hbMakeCodeLengths`, and `BZ2_hbAssignCodes`, all declared in the private header. It also relies on CRC macros and compressor state constants defined there.

## Integration Points
`bzlib.c` calls `BZ2_compressBlock` when a block fills or when flush/finish forces emission. The emitted block format is the exact inverse of what `decompress.c` expects to parse.

## Risks
The code depends on tight bounds and assert checks for selector count, code lengths, and table count. Because buffers are aliased inside `EState`, future changes must preserve the exact ordering of block sort, MTF generation, and bitstream emission. The comments note a historical loop bug and the 17-bit maximum code-length compatibility change, which marks this area as subtle.

## Test/Build Signals
Verbose logging at levels 2 and 3 exposes block sizes, group usage, and serialized section sizes, making this file a likely focus during manual debugging. The fast-path macros and explicit compatibility comments indicate that performance and backward bitstream compatibility are both tested concerns.
