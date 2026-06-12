# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsat-1.c

## Purpose
This file tests signed saturation with immediate limits across LASX lane widths. It checks `__lasx_xvsat_b`, `__lasx_xvsat_h`, `__lasx_xvsat_w`, and `__lasx_xvsat_d`, confirming that each lane is clamped into the signed range implied by the immediate argument.

## Important APIs/Data Structures
- `__m256i`: active vector type used to store all operands and expected outputs.
- `__lasx_xvsat_b/h/w/d(vec, imm)`: signed saturate intrinsics parameterized by lane width and an immediate saturation bound.
- `ASSERTEQ_64(__LINE__, expected, actual)`: line-aware vector equality helper.

The immediate operand is the main semantic driver here: the same intrinsic family is exercised with many distinct saturation limits.

## Control Flow
The file is a long, straight-line set of case blocks arranged roughly by lane width:
- Byte saturation cases first.
- Halfword cases next.
- Word cases next.
- Doubleword cases last.

For each case, the code writes a literal source vector, chooses an immediate bound, encodes the expected clamped vector, then asserts that the intrinsic result matches. The cases intentionally cover:
- Zero vectors and identity behavior.
- Inputs already within range.
- Positive and negative overflow into the clamp boundary.
- Very small immediate bounds such as `0x0` or low-bit-width ranges.
- Large immediates that should effectively preserve more of the original value.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu flags `-mlasx -w -fno-strict-aliasing`

The test assumes GCC correctly maps the immediate argument to the LASX signed-saturation instruction semantics for each width.

## Integration Points
- GCC intrinsic parsing and constant handling for `__lasx_xvsat_*`.
- LoongArch backend lowering for signed clamp instructions.
- Shared vector comparison utilities from the testsuite harness.

This file is part of a pair with `lasx-xvsat-2.c`, which covers the unsigned forms.

## Risks
- Immediate-heavy tests are sensitive to backend encoding or semantic changes, so stale expectations can masquerade as compiler bugs.
- Since the expected values are handwritten, a bad oracle is possible if a saturation boundary is misunderstood.
- The file does not factor out helper logic, so failures require manual inspection of the local constants and the chosen immediate.

## Test/Build Signals
- Passing signal: every signed saturation case succeeds and `main` exits with `0`.
- Failing signal: the assertion macro reports the exact source line of the mismatched `__lasx_xvsat_*` call.
- Build signal: compilation depends on LASX target support and acceptance of immediate-form saturation intrinsics.
