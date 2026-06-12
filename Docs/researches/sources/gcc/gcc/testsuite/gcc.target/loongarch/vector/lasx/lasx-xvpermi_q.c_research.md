# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvpermi_q.c

## Purpose
This file is a small semantic test for `__lasx_xvpermi_q`. It verifies that three selected immediate values produce the expected 256-bit lane permutation results when combining two input vectors.

## Important APIs/data structures
- `__m256i` is used for both inputs and expected outputs.
- `__lasx_xvpermi_q` is the sole tested intrinsic.
- `ASSERTEQ_64` provides the runtime vector equality check.
- The test uses literal 64-bit chunk stores to define both source vectors and the expected permuted vector.

## Control flow
`main` contains three independent cases. Each case writes `op0`, `op1`, and `result`, calls `__lasx_xvpermi_q` with a fixed immediate (`0x22`, `0x31`, or `0x02`), and validates the output immediately. There is no helper abstraction or looping.

## Dependencies
- `lasxintrin.h` for LASX intrinsic declarations.
- `../simd_correctness_check.h` for `ASSERTEQ_64`.
- DejaGNU option set: `-mlasx -w -fno-strict-aliasing`.

## Integration points
The file exercises the direct runtime semantics of the `xvpermi_q` builtin and complements the compile-only optimizer test in `lasx-xvpermi_q-opt.c`. Together they cover both code generation shape and visible value behavior for the same intrinsic family.

## Risks
- Only three immediates are checked, so semantic coverage is intentionally narrow.
- Expected values are hand-coded and not derived algorithmically, which increases review burden.
- The same alias-based vector construction pattern is used here as in other LASX runtime tests.

## Test/build signals
- Build flag signal: `-mlasx -w -fno-strict-aliasing`.
- Runtime validation signal: each call is followed by `ASSERTEQ_64`.
- Completion signal: `main` returns `0` only after all three permutation checks succeed.
