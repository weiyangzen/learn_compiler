# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsubi.c

## Purpose
This file verifies the immediate-form unsigned subtract intrinsics for LSX. It checks that per-lane subtraction by encoded constants behaves correctly across byte, halfword, word, and doubleword widths.

## Important APIs/Data Structures
The main vector type is `__m128i`. The tested APIs are `__lsx_vsubi_bu`, `__lsx_vsubi_hu`, `__lsx_vsubi_wu`, and `__lsx_vsubi_du`, with a `__lsx_vpickve2gr_w` extraction used as an additional scalar observation point.

## Control Flow
`main` repeatedly initializes one operand vector, invokes an immediate subtract intrinsic with a literal constant, and checks the resulting vector against precomputed expected values. The structure is fully straight-line and case-driven.

## Dependencies
The file includes `../simd_correctness_check.h` and `<lsxintrin.h>`. The `dg-options` use the standard LSX intrinsic-test combination of `-mlsx -w -fno-strict-aliasing`.

## Integration Points
This file exercises GCC's handling of immediate operands in LSX arithmetic builtins. It is especially relevant for backend code paths where immediate ranges, sign treatment, and machine mode selection differ by element width.

## Risks
If an encoding bug occurs only for immediates not represented in this file, the regression could slip through. The cast-based vector initialization also remains sensitive to target ABI and representation details.

## Test/Build Signals
The compile signal is successful LSX-enabled translation. The runtime signal is the absence of assertion failures while `main` walks the full set of immediate cases.
