# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvnor.c

## Purpose
This file checks the binary bitwise NOR intrinsic for LASX vectors. It validates that `xvnor` computes `~(op0 | op1)` across all bits of a 256-bit vector without lane-width reinterpretation issues.

## Important APIs/Data Structures
- `__lasx_xvnor_v`: vector bitwise NOR intrinsic under test.
- `__m256i`: used as an untyped 256-bit bit container rather than as arithmetic lanes.
- `ASSERTEQ_64`: compares output and oracle per 64-bit chunk.

## Control Flow
The structure is minimal and linear:
1. Populate `op0`, `op1`, and expected result.
2. Invoke `__lasx_xvnor_v`.
3. Validate with `ASSERTEQ_64`.

The cases target logical identities and mask interactions such as NOR with zero, NOR with all ones, self-NOR, and patterned operands that expose bit placement errors.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

## Integration Points
- Represents the pure logical-operations portion of the LASX testsuite, where the vector is treated as a raw bitfield rather than signed or unsigned arithmetic elements.
- Helps validate that the intrinsic header and backend agree on the semantics of the vector NOR builtin.
- Works alongside `xvor`, `xvorn`, and immediate logical tests to cover the logical-op family.

## Risks
- Since the test operates at whole-bit level, it does not reveal anything about lane typing bugs elsewhere in the pipeline.
- No assembly verification is present.
- The file is shorter than the arithmetic tests and therefore samples fewer complex operand combinations.
- Initialization through pointer casts still depends on the relaxed aliasing build mode used by the suite.

## Test/Build Signals
- Successful run is silent and exits `0`.
- Failure causes a printed mismatch report from `ASSERTEQ_64` and process abort.
- `-mlasx` is required for the intrinsic to compile.
