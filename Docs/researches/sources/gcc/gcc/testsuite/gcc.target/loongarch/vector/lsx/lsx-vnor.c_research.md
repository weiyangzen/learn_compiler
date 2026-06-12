# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vnor.c

## Purpose
Tests vector bitwise NOR. The file checks canonical identities such as `nor(x, x) == ~x`, `nor(0, 0) == all_ones`, and `nor(all_ones, anything) == 0`, plus a few mixed-pattern combinations.

## Important APIs/Data Structures
- `__lsx_vnor_v`: vector NOR intrinsic under test.
- `__m128i`: operand/result container.
- `ASSERTEQ_64`

## Control Flow
The test is short and linear. Each case writes `op0`, `op1`, and the exact expected `~(op0 | op1)` result, then invokes `__lsx_vnor_v` and asserts. Cases cover self-NOR, NOR with zero, and NOR with arbitrary payloads.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile flags

## Integration Points
This file is part of the LSX bitwise-operation microtests and complements `vor`, `vori`, `vnori`, and `vorn`.

## Risks
- Coverage is intentionally small; it confirms core truth-table behavior rather than exhaustive random combinations.
- Since the intrinsic works on raw bits, there is no lane-width variation to expose sub-lane bugs here.

## Test/Build Signals
- Requires LSX-enabled compilation.
- Runtime mismatches raise `ASSERTEQ_64` at the offending case line.
