# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/riscv.c

## Purpose
Implements the most sophisticated BCJ/simple filter in this subset: a RISC-V transformer that handles selected `JAL` calls and sequential `AUIPC+inst2` pc-relative address pairs for both encoding and decoding.

## Important APIs/data structures
- Macros:
  - `NOT_AUIPC_PAIR(auipc, inst2)`
  - `NOT_SPECIAL_AUIPC(auipc, inst2_rs1)`
- Direction-specific transformers:
  - `riscv_encode(...)`
  - `riscv_decode(...)`
- Exported initializers:
  - `lzma_simple_riscv_encoder_init(...)`
  - `lzma_simple_riscv_decoder_init(...)`

## Control flow
The encoder and decoder are intentionally separate. Both walk the stream in 2-byte increments to accommodate compressed 16-bit instructions while only converting selected 32-bit forms. `JAL` handling is straightforward: only calls using `x1` or `x5` are transformed, and the split immediate fields are packed/unpacked around `now_pos + i`.

The more complex path targets `AUIPC+inst2` pairs. The encoder distinguishes ordinary `AUIPC` with `rd != x0/x2` from special/fake forms. Real sequential pairs are converted into a custom 8-byte format where the first word stores an `AUIPC` with special `rd=x2` plus the low 20 bits of `inst2`, and the second word stores the absolute address in big-endian order. When encountering byte patterns that already resemble the special format, the encoder performs “fake” decoding to keep the transform bijective on arbitrary data. The decoder mirrors this split: ordinary-looking pairs are fake-decoded, while `rd==x0/x2` patterns matching the special format are decoded back into real `AUIPC+inst2` using `read32be()` plus sign-compensated address reconstruction.

## Dependencies
- Includes `simple_private.h`.
- Uses helpers like `read32le()`, `read32be()`, `write32le()`, and `write32be()`.
- Depends on the generic simple wrapper for chaining and streaming state.

## Integration points
- Registered as the RISC-V BCJ filter in liblzma’s simple-filter family.
- Designed for both RV32 and RV64, little or big endian data environments, because instruction encoding is always little endian.

## Risks
- This file intentionally relaxes pair detection for `AUIPC+inst2` to improve size/speed; that policy trades a small false-positive risk against code simplicity and ratio.
- The custom special/fake formats are subtle but necessary for bijection on arbitrary data. Regressions here could make encode and decode disagree even on non-code payloads.
- Sequential-only AUIPC pairing leaves some compiler-generated split pairs unfiltered, which is a deliberate ratio/simplicity tradeoff documented in the long design note.

## Test/build signals
- Build signal: encoder and decoder code are compiled independently under `HAVE_ENCODER_RISCV` and `HAVE_DECODER_RISCV`.
- Runtime-related signal: the extensive in-file design document records the architecture constraints and empirical assumptions behind the chosen transformations; it is effectively part of the maintenance contract.
