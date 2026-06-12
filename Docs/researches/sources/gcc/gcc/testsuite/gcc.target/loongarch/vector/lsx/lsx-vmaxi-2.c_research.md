# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmaxi-2.c

## Purpose
This file validates unsigned maximum-with-immediate LSX intrinsics. It covers byte, halfword, word, and doubleword immediate forms where each lane is compared against an unsigned literal. The source has 29 assertions in 222 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmaxi_bu`
- `__lsx_vmaxi_hu`
- `__lsx_vmaxi_wu`
- `__lsx_vmaxi_du`
- `ASSERTEQ_64`

Unlike the signed immediate file, all immediates are expressed as non-negative hex or decimal literals, which matches the unsigned family naming.

## Control Flow
`main` is a pure sequence of immediate-form checks. It starts with byte unsigned maxima, then halfword, then word, then doubleword. Each block writes one vector input and one expected result, calls the intrinsic with an immediate, and asserts equality.

The expected results emphasize where small immediates should replace zero or low-value lanes while leaving larger unsigned lanes intact.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu options `-mlsx -w -fno-strict-aliasing`

## Integration Points
The file sits at the intersection of intrinsic parsing, constant constraint validation, and backend generation for unsigned immediate compares. It complements `lsx-vmax-2.c` by checking the constant-operand form instead of vector-vector form.

## Risks
- The file does not document the valid immediate range, so understanding why specific constants were chosen requires external LSX knowledge.
- Unsigned semantics are inferred from the intrinsic names and expected values.
- The reduced case count versus some sibling files means less diversity of input patterns.

## Test/Build Signals
- Compile-time signal for unsigned immediate intrinsic support.
- Runtime signal for correct per-lane unsigned max against literal constants.
- Cross-file signal: when paired with `lsx-vmaxi-1.c`, it helps isolate signedness bugs in immediate-form lowering.
