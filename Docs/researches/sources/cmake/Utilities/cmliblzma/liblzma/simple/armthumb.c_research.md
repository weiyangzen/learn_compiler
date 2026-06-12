# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/armthumb.c

## Purpose
Implements the ARM-Thumb simple filter that rewrites 32-bit Thumb branch immediates between relative and absolute forms.

## Important APIs/data structures
- Transformer `armthumb_code(...)`.
- Helper `armthumb_coder_init(...)`.
- Exported initializers:
  - `lzma_simple_armthumb_encoder_init(...)`
  - `lzma_simple_armthumb_decoder_init(...)`

## Control flow
The transform advances in 2-byte steps so it can detect 32-bit Thumb branch pairs. When the high-byte patterns match a BL-style encoding, it reconstructs the split immediate, converts between relative and absolute addressing using `now_pos + i + 4`, writes the transformed immediate back, and skips over the second halfword of the converted instruction. The wrapper then exposes this logic through `lzma_simple_coder_init()` with 2-byte alignment.

## Dependencies
- Includes `simple_private.h`.
- Uses the shared simple-filter streaming wrapper.

## Integration points
- Used in the BCJ/simple filter chain for Thumb binaries.

## Risks
- 2-byte stepping with 4-byte instruction reconstruction makes edge buffering and alignment requirements important.
- Pattern checks are lightweight, so non-code data can still produce false positives.

## Test/build signals
- Build signal: exports are gated by `HAVE_ENCODER_ARMTHUMB` and `HAVE_DECODER_ARMTHUMB`.
- Runtime signal: the chosen `alignment=2` in initialization is part of the contract for acceptable `start_offset` values.
