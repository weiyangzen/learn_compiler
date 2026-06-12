# Research: sources/cmake/Utilities/cmzstd/lib/common/entropy_common.c

## Purpose

`entropy_common.c` implements shared FSE and Huffman support routines used by both compression and decompression paths. Its responsibilities here are version/error wrappers plus parsing compact normalized-count and Huffman-stat tables from serialized entropy metadata.

## Important APIs and Data Structures

Public helpers include `FSE_versionNumber()`, `FSE_isError()`, `FSE_getErrorName()`, `HUF_isError()`, `HUF_getErrorName()`, `FSE_readNCount()`, `FSE_readNCount_bmi2()`, `HUF_readStats()`, and `HUF_readStats_wksp()`. Important data inputs are the normalized counter array, Huffman weight array, `rankStats`, `maxSVPtr`, `tableLogPtr`, and temporary workspace for the Huffman path.

## Control Flow

The top-level wrappers delegate all error handling to `error_private.h`. `FSE_readNCount_body()` decodes the compact FSE normalized-count representation from a little-endian bitstream, handling short headers via a padded local buffer, iterating through symbols, expanding zero-run encodings, updating `remaining`/`threshold`, and validating that the counts describe a legal table. `FSE_readNCount_bmi2()` optionally dispatches to a BMI2-attributed clone when that build mode is enabled.

`HUF_readStats_body()` parses Huffman weights from either a special nibble-packed header or an FSE-compressed header, tallies rank statistics, computes the implied final weight from the power-of-two total, validates the tree shape, and returns the number of bytes consumed. `HUF_readStats_wksp()` is the public dispatch wrapper that optionally selects a BMI2-specialized version.

## Dependencies

The file includes `mem.h`, `error_private.h`, `fse.h`, `huf.h`, and `bits.h`. It depends on low-level helpers such as `MEM_readLE32`, `ZSTD_memcpy`, `ZSTD_memset`, `ZSTD_highbit32`, `ZSTD_countTrailingZeros32`, and on error macros like `ERROR(...)`.

## Integration Points

This file is shared infrastructure for the vendored entropy codecs used by Zstandard. Frame and block decoders call these routines to reconstruct FSE and Huffman tables before actual symbol decoding. The build system's `DYNAMIC_BMI2=0` setting means the generic path is used in this vendored build, but the dispatch structure remains in place.

## Risks

The parsing logic is compact and bit-level, so malformed-input handling is the main correctness risk. Off-by-one mistakes in symbol counts, `remaining` thresholds, or implied last-weight derivation would produce either silent table corruption or incorrect rejection of valid streams. The BMI2 duplication also creates a maintenance risk if the specialized and default wrappers ever diverge.

## Test/Build Signals

Relevant signals are entropy-table decode tests with valid and intentionally corrupted headers, coverage of both special-header and FSE-compressed Huffman header paths, and interoperability tests against upstream zstd streams. Since the vendored build disables dynamic BMI2, ordinary builds mainly validate the default path.
