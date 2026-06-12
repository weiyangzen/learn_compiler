# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rsqrte_f64.c

## Purpose
Checks that `rsqrte_f64` maps directly to the floating-point SVE `frsqrte` instruction for 64-bit float.

## Important APIs/Data Structures
- Exercises `svrsqrte` and overloaded `svrsqrte`.
- Uses `TEST_UNIFORM_Z` so the body is only the intrinsic call plus return.

## Control Flow
- The file is a short straight-line set of tied and untied cases.
- The tied and untied cases ensure source-destination aliasing does not change opcode selection.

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
- Expected assembly signal: `frsqrte` is the only data-path opcode in checked functions.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: rsqrte_f64_tied1, rsqrte_f64_untied.
