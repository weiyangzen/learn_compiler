# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vhsubw-2.c

## Purpose
This runtime testcase validates the unsigned LSX widening half-subtract family. It checks that zero-extension is applied before subtraction for byte, halfword, word, and doubleword source lanes and that the resulting widened differences match the architecture semantics.

## Important APIs/data structures
- `__lsx_vhsubw_hu_bu`, `__lsx_vhsubw_wu_hu`, `__lsx_vhsubw_du_wu`, `__lsx_vhsubw_qu_du`: unsigned widening half-subtract intrinsics.
- `__m128i`: packed integer vector storage used throughout.
- `ASSERTEQ_64(__LINE__, expected, actual)`: output verification helper.

## Control flow
`main` runs through a fixed catalog of cases with no loops or branches. Every case constructs two operand vectors, materializes the expected widened subtraction result, executes one `vhsubw` unsigned intrinsic, and checks the answer. The data emphasizes unsigned corner cases such as all-ones values, high-bit-set source lanes, zeros, and mixed patterns that would produce different answers under signed interpretation.

## Dependencies
- `../simd_correctness_check.h` for the assertion macro.
- `<lsxintrin.h>` for the unsigned `vhsubw` intrinsics and vector types.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file pairs with `lsx-vhsubw-1.c` to provide complete signed/unsigned coverage for widening subtraction in the LoongArch LSX testsuite. It contributes directly to GCC backend confidence around unsigned lane widening, operand ordering, and code generation for the relevant builtins.

## Risks
- The raw constants make it hard to infer the mathematical lane-by-lane intent without external LSX documentation.
- As with similar tests, it validates direct intrinsic semantics rather than optimizer recognition of higher-level source constructs.
- Aliasing-based lane setup is intentionally non-idiomatic C and depends on the supplied flags.

## Test/build signals
- Runtime signal: all `ASSERTEQ_64` comparisons must succeed.
- Build signal: the file must compile with LSX enabled.
- Coverage spans all unsigned widening-subtract widths, making the file a useful regression detector for zero-extension and subtraction semantics.
