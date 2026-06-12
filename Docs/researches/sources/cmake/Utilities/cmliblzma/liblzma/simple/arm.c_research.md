# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/arm.c

## Purpose
Implements the ARM BCJ-style simple filter that rewrites ARM branch immediates between relative and absolute forms to improve compressibility.

## Important APIs/data structures
- Local transformer `arm_code(void*, uint32_t now_pos, bool is_encoder, uint8_t *buffer, size_t size)`.
- Initializer helper `arm_coder_init(...)`.
- Exported filter initializers:
  - `lzma_simple_arm_encoder_init(...)`
  - `lzma_simple_arm_decoder_init(...)`

## Control flow
`arm_code()` scans the buffer in 4-byte instruction units and looks for branch instructions whose last byte is `0xEB`. For each hit it reconstructs the 24-bit displacement, shifts it to byte addressing, adds or subtracts the current program-counter position depending on encode vs. decode mode, shifts back to instruction units, and stores the rewritten immediate bytes back into the instruction. The wrapper initializer passes this transform to `lzma_simple_coder_init()` with 4-byte alignment and 4-byte maximum unfiltered tail.

## Dependencies
- Includes `simple_private.h`.
- Relies on `lzma_simple_coder_init()` for streaming/buffering behavior.

## Integration points
- Participates in the simple-filter chain used before or after LZMA coding for ARM binaries.
- Shares the generic simple filter wrapper with the other BCJ architectures.

## Risks
- Pattern matching is intentionally simple and can trigger on non-code data; compression ratio depends on the false-positive balance being acceptable.
- Correctness depends on `start_offset` alignment because branch targets are normalized relative to `now_pos`.

## Test/build signals
- Build signal: encoder and decoder exports are gated by `HAVE_ENCODER_ARM` and `HAVE_DECODER_ARM`.
- Runtime signal: conversion is bijective only when paired with the same start offset and alignment assumptions.
