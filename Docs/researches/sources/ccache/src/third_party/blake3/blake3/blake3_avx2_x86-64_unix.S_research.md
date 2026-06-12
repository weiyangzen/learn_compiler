# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx2_x86-64_unix.S

## Purpose
This file is the Unix x86-64 AVX2 assembly implementation of `blake3_hash_many_avx2`. It hashes multiple independent BLAKE3 inputs in parallel, taking the fast path when at least 8 inputs are available and then falling back to 4-, 2-, and 1-input tail handlers. It exists to replace the portable SIMD/C path with a hand-scheduled implementation tuned for SysV-style calling conventions and Unix object formats.

## Important APIs/Data Structures
- Exported symbols: `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`.
- Internal constant tables in `.rodata`: `ADD0`, `ADD1`, `BLAKE3_IV_0` through `BLAKE3_IV_3`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, and `BLAKE3_IV`.
- Stack-resident scratch buffers hold transposed message words, flag words, rolling counters, and temporary round state.
- Inputs are consumed as an array of input pointers plus block/key/counter/flag parameters; outputs are written as consecutive 32-byte chaining values per input.

## Control Flow
- Function prologue saves SysV callee-saved GPRs, aligns the stack to 64 bytes, and materializes vectorized counter state.
- The main `8`-way path runs when `num_inputs >= 8`. It:
  - Broadcasts the 8-word key into YMM registers.
  - Loads 8 input pointers.
  - Iterates over each 64-byte block with an inner loop.
  - Transposes message bytes from 8 independent inputs into lane-major vectors on the stack.
  - Executes 7 BLAKE3 rounds with AVX2 integer ops, byte-shuffle rotations, and per-round message permutation logic.
  - Writes 8 output chaining values and advances input/output pointers and counters.
- If fewer than 8 inputs remain, tail code checks bitmasks in descending order:
  - `test rsi, 0x4` handles 4 inputs with YMM state split across two 2-lane halves.
  - `test rsi, 0x2` handles 2 inputs.
  - `test rsi, 0x1` handles 1 input using XMM state.
- The epilogue issues `vzeroupper`, restores registers, and returns.

## Dependencies
- Depends on AVX2-capable x86-64 CPUs and assembler support for Intel syntax plus YMM instructions.
- Uses Unix/ELF-specific directives such as `.note.GNU-stack`; optionally emits CET landing support through `_CET_ENDBR` when CET headers/macros are available.
- Relies on the surrounding BLAKE3 integration to pass the same parameter contract used by the C implementations and sibling assembly files.

## Integration Points
- Serves as the AVX2 backend for BLAKE3 “hash many” dispatch in the vendored BLAKE3 code under ccache.
- Shares algorithmic constants, flag semantics, block length, and output layout with the portable implementation and the Windows AVX2 assembly variants.
- The tail handlers preserve the same observable API as the vectorized path, so higher-level dispatch code can treat it as one uniform `hash_many` primitive.

## Risks
- This file is ABI-sensitive: argument offsets, callee-saved register handling, and stack alignment must match the Unix x86-64 ABI exactly.
- The code is heavily unrolled and label-driven; small edits can silently break message permutation, last-block flagging, or counter carry handling.
- Tail paths duplicate substantial logic from the 8-way path, so regressions can affect only 4/2/1-input cases and escape casual testing.
- Portability is intentionally narrow: non-AVX2 CPUs, non-x86-64 targets, or assemblers with different syntax expectations must not build this file.

## Test/Build Signals
- Build signals:
  - The file conditionally distinguishes ELF/Linux and Apple text/data sections.
  - Presence of CET glue indicates builds may enable control-flow enforcement on supported Unix toolchains.
  - No local build guards check CPU support; feature selection is expected to happen in higher-level build or runtime dispatch code.
- Test signals:
  - Correctness should be validated against known-answer tests shared with portable BLAKE3 code.
  - High-value cases are `num_inputs` spanning 1, 2, 4, 8, and mixed tails; multi-block inputs; counter increments across lanes; and final-block flag behavior.
  - Because the function ends with `vzeroupper`, mixed AVX/SSE call-chain tests are relevant for integration and performance hygiene.
