# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvreplgr2vr.c

## Purpose
This file validates scalar-to-vector broadcast intrinsics for LASX. It checks that byte, halfword, word, and doubleword values provided in general-purpose registers are replicated across the full 256-bit vector by `__lasx_xvreplgr2vr_b`, `__lasx_xvreplgr2vr_h`, `__lasx_xvreplgr2vr_w`, and `__lasx_xvreplgr2vr_d`.

## Important APIs/data structures
- Scalar sources are carried in `int` or `long int` variables.
- Vector results and expected values use `__m256i`.
- Tested intrinsics:
  - `__lasx_xvreplgr2vr_b`
  - `__lasx_xvreplgr2vr_h`
  - `__lasx_xvreplgr2vr_w`
  - `__lasx_xvreplgr2vr_d`
- `ASSERTEQ_64` is the vector verification primitive.

## Control flow
The file is a long sequence of independent broadcast cases. Each case sets a scalar source, writes the expected replicated vector pattern into `__m256i_result`, calls one replication intrinsic, and checks the output. The cases include zeros, all-ones values, small constants, patterned values like `0x20202020`, and doubleword broadcasts.

## Dependencies
- `lasxintrin.h` for the broadcast intrinsic declarations.
- `../simd_correctness_check.h` for `ASSERTEQ_64`.
- DejaGNU options: `-mlasx -w -fno-strict-aliasing`.

## Integration points
This source validates the GCC builtin interface for turning scalar GPR values into full LASX vector registers. It therefore sits at an important scalar/vector boundary distinct from the vector-to-scalar extraction tests in `lasx-xvpickve2gr.c`.

## Risks
- The file contains many repeated zero and near-duplicate cases, which increases length without always increasing conceptual coverage.
- Expected replication patterns are all literal, so there is no compact explanation of sign/zero handling beyond the constants themselves.
- As with nearby tests, the vector result is built through casted stores and depends on the local aliasing convention.

## Test/build signals
- Build flag signal: `-mlasx -w -fno-strict-aliasing`.
- Runtime correctness signal: every broadcast call is followed by `ASSERTEQ_64`.
- Completion signal: a successful run reaches the final `return 0;`.
