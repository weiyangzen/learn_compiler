# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gather_earlyclobber.c

## Purpose
Covers ACLE gather-load intrinsics whose result is used in a subsequent add. The key point is register allocation: the loaded vector must not overwrite the incoming base or offset vector when the gather operand is also live at the add site.

## Important APIs/data structures
Visible helpers or generated entry points include food, svadd_u64_x, svld1_gather_offset, foodb, svld1_gather_u64, foodff, svldff1_gather_u64, foow, svadd_u32_x, svld1_gather_u32, foowff, svldff1_gather_u32, fooubd, svld1ub_gather_offset_u64, and 3 more. Header dependencies visible in the file are <arm_sve.h>.

## Control flow
The file's executable logic is small and test-oriented: function-body regex comments that describe the expected lowering. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Addressing-mode choice, earlyclobber register allocation, and redundant sign/zero extension are the main backend hazards.

## Test/build signals
`dg-do`: compile. `dg-options`: none. `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
