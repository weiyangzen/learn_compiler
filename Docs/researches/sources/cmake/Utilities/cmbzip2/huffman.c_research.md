# Research: sources/cmake/Utilities/cmbzip2/huffman.c

## Purpose
This file contains the low-level Huffman helper routines shared by compression and decompression. It is responsible for generating bounded code lengths, assigning canonical codes, and building decoder lookup tables from those lengths.

## Important APIs/Data Structures
The exported functions are `BZ2_hbMakeCodeLengths`, `BZ2_hbAssignCodes`, and `BZ2_hbCreateDecodeTables`. Internally, `BZ2_hbMakeCodeLengths` uses local `heap`, `weight`, and `parent` arrays sized against `BZ_MAX_ALPHA_SIZE`, plus macros such as `UPHEAP`, `DOWNHEAP`, and `ADDWEIGHTS`.

## Control Flow
`BZ2_hbMakeCodeLengths` builds a Huffman tree from symbol frequencies using a binary heap of nodes, then walks parent chains to compute code lengths. If any length exceeds `maxLen`, it rescales weights and repeats until all codes satisfy the bound. `BZ2_hbAssignCodes` then assigns canonical code values by increasing code length. `BZ2_hbCreateDecodeTables` inverts that representation for decoding by computing `perm`, cumulative `base`, and `limit` tables indexed by code length.

## Dependencies
The file includes `bzlib_private.h` for integer types, constants, and assertions.

## Integration Points
`compress.c` uses `BZ2_hbMakeCodeLengths` and `BZ2_hbAssignCodes` while building block Huffman tables. `decompress.c` uses `BZ2_hbCreateDecodeTables` to reconstruct fast decode tables from the transmitted code lengths.

## Risks
The bounded-length regeneration loop is subtle and directly affects format compatibility. The comments note a historical off-by-one bug in the weight-rescaling loop and explain why modern compressors cap codes at 17 bits while the decompressor still accepts up to 20 bits for backward compatibility. Any change here can break interoperability even if local tests still pass.

## Test/Build Signals
This file contains some of the clearest compatibility commentary in the bundle. The explicit discussion of old versus new maximum code lengths is a strong signal that cross-version bitstream testing matters for this module.
