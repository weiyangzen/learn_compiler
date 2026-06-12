# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vorn.c

## Purpose
Validates vector OR-NOT behavior, effectively `op0 | ~op1`. The file checks extreme identities such as OR with the complement of zero yielding all ones, OR with the complement of all ones yielding the left operand, and mixed-payload combinations.

## Important APIs/Data Structures
- `__lsx_vorn_v`
- `__m128i`
- `ASSERTEQ_64`

## Control Flow
The file is a short linear set of logical regression cases. Each block initializes two operands, writes the expected `op0 | ~op1` result, invokes `__lsx_vorn_v`, and asserts. Several cases intentionally use identical operands or all-zero/all-one operands to anchor the truth table.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile flags from the DejaGnu comment

## Integration Points
This source completes the small bitwise family in this work item: `vor`, `vnor`, `vori`, and `vnori`. It ensures the NOT is applied to the second operand, not the first, and that GCC maps the intrinsic to the correct LSX instruction.

## Risks
- The file is concise, so subtle mixed-bit regressions outside these examples could escape.
- Logical semantics are easy to invert mentally; the test’s value lies mainly in acting as a stable regression oracle.

## Test/Build Signals
- Must compile for LSX.
- `ASSERTEQ_64` provides line-specific failure reporting for each logical identity case.
