# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vabsd-1.c

## Purpose
This is a runtime SIMD correctness test for the signed absolute-difference LSX intrinsics `vabsd` across byte, halfword, word, and doubleword lane widths.

## Important APIs/data structures
The file includes `lsxintrin.h` and a shared correctness harness header, then works almost entirely with `__m128i`. Test vectors are populated by writing 64-bit chunks through `unsigned long *` aliases into `__m128i_op0`, `__m128i_op1`, and `__m128i_result`. The important APIs are `__lsx_vabsd_b`, `__lsx_vabsd_h`, `__lsx_vabsd_w`, `__lsx_vabsd_d`, and `ASSERTEQ_64`.

## Control flow
`main` is a long linear sequence of cases. For each case it initializes input vectors and an expected result, executes one intrinsic, and checks the output with `ASSERTEQ_64 (__LINE__, expected, actual)`. The file groups cases by intrinsic, moving from byte to halfword to word and doubleword signed absolute differences.

## Dependencies
It depends on the LSX intrinsic header, the external assertion macros supplied by the correctness harness, GNU aliasing behavior under `-fno-strict-aliasing`, and a runtime environment that can execute LSX code.

## Integration points
Unlike the compile-only tests, this file validates end-to-end intrinsic semantics: header declaration, compiler lowering, generated machine code, and actual execution results. The chosen input patterns include zeros, negatives, mixed-sign values, and boundary-looking constants, so it also acts as a regression suite for lane-wise sign handling.

## Risks
The harness logic is external and not visible here, so failures depend on that infrastructure working correctly. The manual pattern encoding via 64-bit stores is efficient but opaque, which makes intent harder to audit. Coverage is finite and hand-picked, so some corner cases may remain untested.

## Test/build signals
The build uses `-mlsx -w -fno-strict-aliasing`. A passing run means every `ASSERTEQ_64` check succeeds for the signed `vabsd` variants. Any mismatch identifies a semantic regression in instruction lowering or execution.
