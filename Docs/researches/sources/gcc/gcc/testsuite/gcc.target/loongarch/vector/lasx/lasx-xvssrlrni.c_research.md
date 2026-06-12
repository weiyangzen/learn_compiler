# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvssrlrni.c

## Purpose
This file is a runtime correctness test for the immediate-form LASX `xvssrlrni*` intrinsics. It verifies saturating shift-right, rounding, and narrowing when the shift amount is encoded as an immediate operand, including both signed and unsigned destination forms and widths up to the `q` source form.

## Important APIs/Data Structures
- `__lasx_xvssrlrni_b_h`, `__lasx_xvssrlrni_bu_h`, `__lasx_xvssrlrni_h_w`, `__lasx_xvssrlrni_hu_w`, `__lasx_xvssrlrni_w_d`, `__lasx_xvssrlrni_wu_d`, `__lasx_xvssrlrni_d_q`, `__lasx_xvssrlrni_du_q`: the eight intrinsic variants covered.
- `__m256i`: the only meaningful data container in the test; floating-point vector declarations are present but unused.
- `ASSERTEQ_64`: shared vector equality checker from `simd_correctness_check.h`.
- Immediate literals such as `0xa`, `0x10`, `0x7c`, `0x62`, and `0x0`: these are part of the API contract being tested, because immediate encoding and range handling matter for these intrinsics.

## Control Flow
`main()` is linear and repetitive. For each case, the test initializes operand vectors and an expected vector, calls one intrinsic with a constant immediate, and checks the result. There are 76 assertion sites in total, making this one of the denser LASX regression files in the subset.

Coverage is distributed across all immediate variants: 15 calls to `wu_d`, 13 to `b_h`, 11 to `d_q`, 10 to `bu_h`, 8 each to `du_q` and `h_w`, 7 to `w_d`, and 4 to `hu_w`. The chosen immediates range from zero to large values such as `0x7c`, indicating the test is intentionally probing immediate-boundary behavior in addition to numeric saturation.

## Dependencies
- `../simd_correctness_check.h` for `ASSERTEQ_64`.
- `<lasxintrin.h>` for LASX intrinsic declarations.
- GCC `dg-options` metadata with `-mlasx -w -fno-strict-aliasing`.

## Integration Points
- Integrates directly with GCC’s LoongArch backend testsuite for LASX intrinsic lowering.
- Complements `lasx-xvssrlrn.c` by testing the immediate-operand form of the same operation family.
- Uses the same common harness and data-initialization style as neighboring LASX intrinsic tests, which keeps failures comparable across files.

## Risks
- The test corpus is example-based, so it can miss untested immediate values or backend bugs that only manifest under different register allocation or optimization conditions.
- As with sibling runtime tests, heavy aliasing-based initialization is practical for bit-exact vectors but intentionally steps outside normal C style.
- The file checks results, not emitted mnemonics, so instruction-selection regressions that preserve semantics would not be caught here.

## Test/Build Signals
- Build signal: compilation requires LASX enabled through `-mlasx`.
- Runtime signal: all 76 `ASSERTEQ_64` comparisons must pass.
- Coverage signal: unlike many small smoke tests, this file explicitly exercises both signed and unsigned variants plus `d_q`/`du_q`, which makes it a stronger backend regression sentinel for immediate-form narrowing shifts.
