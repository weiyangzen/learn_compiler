# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rsqrts_f32.c

## Purpose
Checks that `rsqrts_f32` maps directly to the floating-point SVE `frsqrts` instruction for 32-bit float.

## Important APIs/Data Structures
- Exercises `svrsqrts` and overloaded `svrsqrts`.
- Uses `TEST_UNIFORM_Z` so the body is only the intrinsic call plus return.

## Control Flow
- The file is a short straight-line set of tied and untied cases.
- `rsqrte` uses one source operand; `rsqrts` checks both tied-first and tied-second binary operand placements before the fully untied case.

## Dependencies
- Depends on `test_sve_acle.h` and the dejagnu `check-function-bodies` helper.
- Requires ACLE SVE type definitions from the shared harness include stack.

## Integration Points
- Validates the ACLE to backend mapping for reciprocal square-root estimate/refinement intrinsics.
- Provides width-specific coverage for half, single, or double precision depending on the file.

## Risks
- Any extra move inserted around tied operands will violate the compact regex expectations.
- Backend opcode selection regressions can swap estimate/refinement forms without C-level type errors.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: `frsqrts` is the only data-path opcode in checked functions.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: rsqrts_f32_tied1, rsqrts_f32_tied2, rsqrts_f32_untied.
