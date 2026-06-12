# Research: sources/cmake/Utilities/cmbzip2/decompress.c

## Purpose
This file implements the core bzip2 block parser and inverse transform setup. It decodes stream headers, mapping tables, selectors, Huffman code lengths, and move-to-front data, then reconstructs the structures needed for final output expansion.

## Important APIs/Data Structures
The exported functions are `BZ2_decompress` and `BZ2_indexIntoF`. The key data structure is `DState`, especially its `state` field, saved local variables, symbol maps, decode tables (`limit`, `base`, `perm`, `minLens`), output-reconstruction buffers (`tt` or `ll16`/`ll4`), and counters such as `nblock_used`, `origPtr`, and `cftab`.

## Control Flow
`BZ2_decompress` is a resumable state machine. The macros `GET_BITS`, `GET_UCHAR`, and `GET_MTF_VAL` consume bits and can return early with `BZ_OK` when input is exhausted, saving all working locals back into `DState` before exit. The parser first validates the `"BZh"` stream header and block size, allocates either fast or small-mode storage, then reads either a block header or the end-of-stream trailer.

For blocks, it reads the stored CRC, randomization bit, original pointer, symbol-usage map, selector list, and Huffman code lengths. It builds canonical decode tables using `BZ2_hbCreateDecodeTables`, then decodes the MTF stream until `EOB`, handling `BZ_RUNA` / `BZ_RUNB` run expansion with an overflow guard on `N`. Once the block contents are recovered, it constructs cumulative frequency tables and then materializes either `T^-1` in `tt` or a packed small-mode equivalent in `ll16`/`ll4`. At that point it switches the state to `BZ_X_OUTPUT` so `bzlib.c` can perform the final run-length undo and CRC validation.

## Dependencies
This file includes `bzlib_private.h` and depends on constants, assertions, randomization helpers, and `BZ2_hbCreateDecodeTables` from `huffman.c`.

## Integration Points
`bzlib.c` calls `BZ2_decompress` whenever the outer decompressor needs another parsed block or trailer. The exact block layout consumed here must stay in lockstep with what `compress.c` emits.

## Risks
This is one of the highest-risk files in the bundle. It contains complex resumable control flow, many format-validity checks, and two storage modes. The save/restore list must match local variables exactly. Bounds handling around selectors, code lengths, `origPtr`, run expansion, and `nblockMAX` is security-critical.

## Test/Build Signals
The file is full of explicit `BZ_DATA_ERROR` paths, showing that malformed-input handling is a primary concern. Support for old randomised blocks and both fast/small decode modes signals compatibility testing across historical bitstreams and memory-constrained configurations.
