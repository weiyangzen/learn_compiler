# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsadd-2.c

## Purpose
This file covers the unsigned saturating-add side of the LASX addition family. It verifies `__lasx_xvsadd_bu`, `__lasx_xvsadd_hu`, and `__lasx_xvsadd_wu`, checking that each lane clamps to the unsigned maximum instead of wrapping when overflow occurs.

## Important APIs/Data Structures
- `__m256i`: sole active vector type for inputs, outputs, and expectations.
- `__lasx_xvsadd_bu/hu/wu(...)`: unsigned saturating add intrinsics for byte, halfword, and word lanes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness comparison macro.

Expected results are encoded as full 256-bit vectors, allowing one call to validate several saturated and non-saturated lanes at once.

## Control Flow
`main` is a sequence of independent test vectors grouped by width:
- Byte unsigned saturation cases first.
- Halfword unsigned saturation cases next.
- Word unsigned saturation cases last.

Every case follows the same structure: initialize operands, set the expected vector, invoke the intrinsic, assert equality. The data emphasizes max-value lanes, zero inputs, identical operand pairs, and mixed vectors where only selected lanes should clamp.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

The file relies on GCC honoring unsigned lane interpretation when lowering the saturating operations.

## Integration Points
- LASX intrinsic declarations and builtin mapping in GCC.
- LoongArch backend code generation for unsigned saturating arithmetic.
- The shared testsuite runtime comparison harness.

This file complements `lasx-xvsadd-1.c`; together they split signed and unsigned saturating-add coverage.

## Risks
- The file stops at byte/halfword/word widths, so any separate 64-bit saturation behavior is out of scope.
- Case selection is manual and therefore biased toward known edge values.
- Unsigned saturation expectations are encoded indirectly through hexadecimal chunks, which can be harder to audit at a glance than generated reference values.

## Test/Build Signals
- Success: all unsigned saturating-add assertions pass and the program returns `0`.
- Failure: `ASSERTEQ_64` pinpoints the failing call site by line.
- Build signal: inability to compile the `__lasx_xvsadd_*u` intrinsics indicates LASX support or header mismatches.
