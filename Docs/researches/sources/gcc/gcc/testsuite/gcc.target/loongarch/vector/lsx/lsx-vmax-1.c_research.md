# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmax-1.c

## Purpose
This file tests signed vector maximum intrinsics for LSX across byte, halfword, word, and doubleword element widths. It uses literal vector constants to ensure the compiler emits correct signed compare-and-select behavior. The file has 33 assertion checks in 316 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmax_b`
- `__lsx_vmax_h`
- `__lsx_vmax_w`
- `__lsx_vmax_d`
- `ASSERTEQ_64`

The signedness is inferred from the plain `vmax_*` names, contrasted with the `*_bu`, `*_hu`, `*_wu`, and `*_du` variants in the sibling unsigned file.

## Control Flow
The test is a flat list of cases. Each case writes `op0`, `op1`, and `result`, calls one `vmax` intrinsic, and asserts exact equality. The file is organized by lane width:
1. signed byte maxima
2. signed halfword maxima
3. signed word maxima
4. signed doubleword maxima

The expected results show lane-wise selection rather than scalar interpretation of the 128-bit value.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This source integrates with GCC's LSX vector comparison and selection lowering. It validates that intrinsic calls map to signed per-lane max behavior at each width, and that the testsuite harness can observe the full 128-bit result accurately.

## Risks
- Coverage is example-driven, not exhaustive. Boundary values like `0x80`, `0x8000`, and negative-looking patterns appear, but only in chosen combinations.
- A large portion of the file is mechanically repetitive, making human review prone to skipping subtle oracle mistakes.
- The report's signedness interpretation is based on the intrinsic family naming convention present in these files.

## Test/Build Signals
- Passing compilation proves LSX max intrinsics are available for all four signed widths.
- Passing execution proves lane-wise signed maximum selection matches the embedded expected vectors.
- The file is a focused regression signal for signed compare semantics rather than general arithmetic.
