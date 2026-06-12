# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvhsubw-1.c

## Purpose
This runtime LASX correctness test covers the signed horizontal widening-subtract family. It checks that GCC lowers and executes `__lasx_xvhsubw_h_b`, `__lasx_xvhsubw_w_h`, `__lasx_xvhsubw_d_w`, and `__lasx_xvhsubw_q_d` with the exact lane results expected for zero, all-one, mixed-sign, and boundary-heavy inputs.

## Important APIs/Data Structures
- `__m256i` is the real payload type for all inputs, expected vectors, and outputs.
- `__lasx_xvhsubw_h_b`, `__lasx_xvhsubw_w_h`, `__lasx_xvhsubw_d_w`, and `__lasx_xvhsubw_q_d` are the tested LASX intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)` from `../simd_correctness_check.h` is the only oracle.
- The file also declares `__m256`, `__m256d`, and several scalar temporaries, but they are largely template residue rather than active logic.

## Control Flow
- `main` is a straight-line sequence of hand-written test cases with no loops or branches.
- Each case writes raw 64-bit chunks into two source vectors and one expected-result vector, invokes one intrinsic, and immediately asserts equality.
- Coverage is grouped by widening stage: byte-to-halfword, halfword-to-word, word-to-doubleword, and doubleword-to-quadword-style result packing.
- The tail of the file still follows the same pattern, ending with `__lasx_xvhsubw_q_d` cases and a final `return 0`.

## Dependencies
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for LASX builtin declarations.
- `../simd_correctness_check.h` for equality assertions and runtime failure handling.
- A test environment capable of compiling and running LASX code.

## Integration Points
- Exercises GCC builtin lowering for four signed `xvhsubw` width combinations in one file.
- Uses the common LoongArch SIMD runtime harness shared by nearby LASX tests, so failures feed into the same DejaGnu runtime path.
- The explicit constant images make it a backend semantic check rather than a vectorizer or optimizer pattern test.

## Risks
- The test verifies results only; it does not prove a specific assembly mnemonic was emitted.
- Lane semantics are encoded only in constants, so future readers must infer exact horizontal pairing rules from the expected vectors.
- The file relies on pointer punning into `__m256i` storage and suppresses strict-aliasing concerns with test flags, which is fine for the harness but not representative application code.

## Test/Build Signals
- A passing run is `main` completing all `ASSERTEQ_64` checks and returning `0`.
- Coverage includes many sign-sensitive and saturation-adjacent constants, so regressions in signed widening subtraction should show up as deterministic runtime mismatches.
- There are no `dg-final` assembler scans in this file; the signal is entirely runtime value correctness.
