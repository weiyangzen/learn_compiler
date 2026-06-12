# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitsel.c

## Purpose
This file tests LSX vector bit-selection with an explicit mask vector. It validates that `__lsx_vbitsel_v` chooses bits from two source vectors according to the third operand's mask bits.

## Important APIs and Data Structures
- `__lsx_vbitsel_v`
- `__lsx_vpickve2gr_w` appears once as an auxiliary lane extraction call.
- `__m128i` vectors represent source A, source B, the selection mask, and the expected output.
- `ASSERTEQ_64` checks the final vector.

## Control Flow
The file is short and direct. Each test case initializes `op0`, `op1`, and `op2` (mask), calls `__lsx_vbitsel_v(op0, op1, op2)`, and compares the output against a precomputed literal. The patterns cover degenerate masks such as all-zero and all-one, identical data/mask interactions, and mixed masks where bits are drawn from both source vectors. The one `__lsx_vpickve2gr_w` call does not participate in pass/fail logic.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU flags: `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file is part of GCC's LoongArch LSX execution tests and specifically exercises ternary intrinsic lowering, which is structurally different from the binary arithmetic and logical cases around it.

## Risks
- Ternary bit selection is easy to misread because the chosen source for set versus clear mask bits is not documented inline.
- The file is compact, so it provides less variety than some arithmetic tests.
- The unused extraction call may confuse a quick audit.

## Test/Build Signals
- Requires successful LSX compilation.
- Runtime assertions validate mask-driven bit blending.
- All-zero and all-one mask cases serve as strong identity checks for operand ordering.
