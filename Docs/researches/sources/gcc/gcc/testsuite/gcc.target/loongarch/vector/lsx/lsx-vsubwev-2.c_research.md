# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsubwev-2.c

## Purpose
This file is the unsigned companion to `lsx-vsubwev-1.c`. It validates widening subtraction on even lanes for unsigned source element types and larger unsigned result modes.

## Important APIs/Data Structures
The main data type is `__m128i`. The intrinsic family includes `__lsx_vsubwev_h_bu`, `__lsx_vsubwev_w_hu`, `__lsx_vsubwev_d_wu`, and `__lsx_vsubwev_q_du`; the file also uses `__lsx_vpickve2gr_w` once for a scalar lane observation.

## Control Flow
`main` proceeds through many manually specified cases. Each case populates the source vectors, performs one widening-even subtraction, and compares the produced vector against a literal expected result.

## Dependencies
The file includes `<lsxintrin.h>` and `../simd_correctness_check.h`, and it is built with `-mlsx -w -fno-strict-aliasing`. Those dependencies match the rest of the large LSX intrinsic correctness suite.

## Integration Points
The report covers GCC's unsigned widening subtract builtins on LoongArch LSX. It is useful because unsigned widening and signed widening frequently use distinct backend expansion rules and saturation-free arithmetic paths.

## Risks
Unsigned widening bugs near zero and near maximum values are the main target, but value coverage is still finite. The test also relies on the expected lane ordering implied by raw 64-bit writes into vector storage.

## Test/Build Signals
Build success means the file compiles for an LSX target. Test success means `main` completes with every `ASSERTEQ_64` check passing and no abort from the harness.
