# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/arm64.c

## Purpose
Implements the ARM64 simple filter, converting selected pc-relative `BL` and `ADRP` immediates into forms that improve redundancy in executable code.

## Important APIs/data structures
- Transformer `arm64_code(...)`.
- Initializer helper `arm64_coder_init(...)`.
- Exported initializers:
  - `lzma_simple_arm64_encoder_init(...)`
  - `lzma_simple_arm64_decoder_init(...)`

## Control flow
The transformer walks 4-byte instructions, reading each with `read32le()`. It recognizes `BL` by opcode top bits and rewrites the full 26-bit call target relative to `pc >> 2`. It separately recognizes `ADRP` with a masked opcode test, limits conversions to a reduced +/-512 MiB range to reduce false positives, then rewrites the split page-relative immediate fields around `pc >> 12`. The function returns the number of processed bytes, and the generic simple wrapper handles buffering around incomplete trailing bytes.

## Dependencies
- Includes `simple_private.h`.
- Uses endian helpers like `read32le()` and `write32le()` from liblzma common headers pulled through the simple filter stack.

## Integration points
- Registered through the generic simple-coder wrapper with 4-byte alignment.
- Intended for executable-code preprocessing before LZMA compression or after decompression.

## Risks
- The filter deliberately ignores other branch forms (`B`, `ADR`) because they reduced compression; changing that policy would require retuning for false positives.
- Clang auto-vectorization is explicitly disabled due to severe code-size and performance regressions, so build-tool changes can materially affect behavior.
- Like all BCJ filters, incorrect `start_offset` handling can reduce reversibility on embedded or concatenated binaries.

## Test/build signals
- Build signal: per-direction exports are gated by `HAVE_ENCODER_ARM64` and `HAVE_DECODER_ARM64`.
- Runtime-related signal: comments document empirical false-positive/range tradeoffs for `BL` and `ADRP`, which acts as maintenance guidance when evaluating filter changes.
