# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse2_x86-64_unix.S

## Purpose
`blake3_sse2_x86-64_unix.S` is the hand-written Unix x86-64 SSE2 assembly implementation of the BLAKE3 SSE2 backend. It exports the same public primitives as the C SSE2 file, but does so with explicit register scheduling, stack layout, constant tables, and tail handling for 4-way, 2-way, and 1-way hashing. This file exists to deliver the x86-64 fast path without relying on compiler code generation.

## Important APIs/data structures
- Exported symbols:
  - `blake3_hash_many_sse2` / `_blake3_hash_many_sse2`
  - `blake3_compress_in_place_sse2` / `_blake3_compress_in_place_sse2`
  - `blake3_compress_xof_sse2` / `_blake3_compress_xof_sse2`
- Constant/data tables in `.rodata` / `.static_data`:
  - `BLAKE3_IV`, `BLAKE3_IV_0..3`
  - `ADD0`, `ADD1`
  - `BLAKE3_BLOCK_LEN`
  - `CMP_MSB_MASK`
  - `PBLENDW_0x33_MASK`, `PBLENDW_0xCC_MASK`, `PBLENDW_0x3F_MASK`, `PBLENDW_0xC0_MASK`
- Control labels reflect structure rather than functions:
  - Main batched loop labels such as `2`, `9`
  - Tail paths for 2-input and 1-input leftovers
  - Entry points for compression and XOF routines

## Control flow
- The file starts with platform-specific section directives:
  - GNU-stack note on Linux ELF.
  - Optional CET header handling and `_CET_ENDBR` at entry points.
  - Dual symbol naming to support Mach-O underscore prefixes and generic ELF exports.
- `blake3_hash_many_sse2`:
  - Saves callee-saved registers, aligns the stack, and constructs counter vectors using `ADD0`, `ADD1`, and signed-compare carry logic.
  - Processes four inputs at a time when `num_inputs >= 4`.
  - For each block, loads four independent message blocks, transposes them into SIMD-friendly layout with `punpck*` instructions, executes the seven BLAKE3 rounds using explicit SSE2 arithmetic/shuffle sequences, then transposes results back to output-major order.
  - After each 4-way group it updates the vectorized counters and advances input/output pointers.
  - If fewer than four inputs remain, it drops into separate 2-way and 1-way tail paths rather than calling back into C.
- `blake3_compress_in_place_sse2`:
  - Loads the chaining value and block, builds the counter/block metadata lane, runs seven rounds, folds the state, and writes the updated chaining value back in place.
- `blake3_compress_xof_sse2`:
  - Shares the same round structure but emits both halves of the 64-byte XOF output.

## Dependencies
- GNU/Clang style assembler preprocessing for `#if`, `#include`, and macro branches.
- Unix x86-64 calling conventions and section naming.
- The dispatch layer and header declarations in `blake3_impl.h` must match the exported symbol names and argument ordering.
- CPU feature selection is external; this file assumes it is only called on SSE2-capable machines.

## Integration points
- `blake3_dispatch.c` selects these symbols when SSE2 is the best available x86 backend.
- The exported symbol names deliberately mirror the prototypes in `blake3_impl.h`, including underscore aliases for platform linker conventions.
- The constant tables encode the same message permutation strategy seen in `blake3_sse2.c`, so this file is the assembly realization of that backend contract.
- The CET entry decoration shows integration with hardened toolchains on supported Linux builds.

## Risks
- This file is architecture-, ABI-, and assembler-specific. Any calling-convention mismatch or constant-table error would become a hard-to-debug crash or silent corruption.
- Tail handling is in assembly rather than delegated to the C fallback, so correctness has to be maintained across 4-way, 2-way, and 1-way logic independently.
- The pervasive use of numeric local labels and manual stack-slot addressing raises maintenance cost.
- Because this is Unix-specific assembly, parity with the intrinsic implementation and with Windows assembly must be maintained manually.

## Test/build signals
- The file includes conditional support for Linux ELF, Apple, and CET-enabled environments, showing it is expected to build under multiple Unix-like toolchains.
- Dual exported symbol naming indicates deliberate support for Mach-O and ELF linkers.
- The separate tail paths imply testing should cover batch sizes `>=4`, `2`, and `1`, plus XOF and in-place compression entry points.
- The presence of both C and assembly SSE2 implementations is itself a signal that backend parity testing is important even if not shown here.
