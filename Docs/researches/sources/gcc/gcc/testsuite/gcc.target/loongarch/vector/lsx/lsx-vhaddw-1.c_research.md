# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vhaddw-1.c

## Purpose
This runtime test validates the signed widening half-add intrinsic family for LSX. It checks byte-to-halfword, halfword-to-word, word-to-doubleword, and doubleword-to-quadword forms, verifying that adjacent signed lanes are widened and added correctly across representative data patterns.

## Important APIs/data structures
- `__lsx_vhaddw_h_b`, `__lsx_vhaddw_w_h`, `__lsx_vhaddw_d_w`, `__lsx_vhaddw_q_d`: signed widening half-add intrinsics at successive element widths.
- `__m128i`: the only actively used payload type; inputs and outputs are treated as packed integer vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validates each 128-bit result.

## Control flow
The file uses one straight-line `main` function. For each test case, two input vectors are populated with explicit 64-bit chunks, an expected result vector is written, one `vhaddw` intrinsic is called, and the result is checked immediately. The test transitions from narrow forms to wider forms and mixes zero vectors, all-ones vectors, sign-heavy patterns, and realistic mixed data to stress signed extension behavior during widening.

## Dependencies
- `../simd_correctness_check.h` for result checking.
- `<lsxintrin.h>` for the LSX widening-add intrinsics and vector type definitions.
- DejaGNU compile options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file is part of the GCC LoongArch LSX intrinsic correctness suite. It specifically targets backend lowering and semantic correctness for signed `vhaddw` builtins, and it shares the same harness and idioms as neighboring arithmetic tests such as `vhsubw` and `vmadd`.

## Risks
- The file’s meaning depends on LSX lane ordering and signed-widening semantics, which are not explained locally.
- The `q_d` form is still validated through a 128-bit comparison helper, so the test checks the observable packed result but does not provide a high-level model for the widened internal interpretation.
- Manual expected constants increase maintenance cost when backend semantics change or documentation needs to be audited.

## Test/build signals
- Runtime pass/fail comes exclusively from `ASSERTEQ_64` after each intrinsic call.
- Successful compilation under `-mlsx` confirms the builtin family is available for the target.
- Because the file samples all signed width transitions, it provides a useful regression signal for widening-add instruction selection and sign-extension logic.
