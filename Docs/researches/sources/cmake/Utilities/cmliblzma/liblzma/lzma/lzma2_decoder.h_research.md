# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma2_decoder.h

## Purpose
Declares the raw-decoder hooks and property-decoding helpers for LZMA2.

## Important APIs/Data Structures
- `lzma_lzma2_decoder_init()`: raw LZMA2 decoder initializer declaration.
- `lzma_lzma2_decoder_memusage()`: memusage declaration.
- `lzma_lzma2_props_decode()`: declaration for decoding external one-byte LZMA2 properties.

## Control Flow
The header itself has no runtime logic; it exposes the three entry points implemented in `lzma2_decoder.c`.

## Dependencies
Includes `common.h` for base liblzma types and filter-chain declarations.

## Integration Points
Used by raw-decoder registration and by container code that needs to turn serialized LZMA2 properties into decoder options.

## Risks
The properties API is small but strict, so callers must supply exactly one byte and treat reserved bits as fatal.

## Test/Build Signals
Compile/link correctness is the direct signal; runtime validation comes from LZMA2 decode/property tests.
