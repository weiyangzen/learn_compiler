# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/powerpc.c

## Purpose
Implements the PowerPC big-endian branch converter that rewrites 24-bit branch displacements between relative and absolute representations.

## Important APIs/data structures
- Transformer `powerpc_code(...)`.
- Helper `powerpc_coder_init(...)`.
- Exported initializers:
  - `lzma_simple_powerpc_encoder_init(...)`
  - `lzma_simple_powerpc_decoder_init(...)`

## Control flow
The function iterates over 4-byte instructions, recognizes PowerPC branch encodings by opcode and low-bit checks, reconstructs the branch target field from big-endian bytes, adds or subtracts the current instruction position depending on direction, and writes the resulting displacement back while preserving the low control bits. The generic simple wrapper exposes this with 4-byte alignment.

## Dependencies
- Includes `simple_private.h`.
- Uses `lzma_simple_coder_init()` for the actual filter-chain node.

## Integration points
- One of the architecture-specific simple filters available to raw encoder/decoder pipelines.

## Risks
- The filter assumes big-endian instruction encoding, so misuse on mismatched data would corrupt bytes while still looking syntactically valid.
- Pattern matching is intentionally narrow but not formally decoding full instructions, so false positives remain possible.

## Test/build signals
- Build signal: exports are gated by `HAVE_ENCODER_POWERPC` and `HAVE_DECODER_POWERPC`.
- Runtime signal: conversion preserves the low two control bits, which is an important correctness invariant for encode/decode symmetry.
