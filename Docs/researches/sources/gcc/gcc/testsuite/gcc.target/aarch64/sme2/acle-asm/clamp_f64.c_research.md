# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/clamp_f64.c

## Purpose
This file checks SME2 ACLE lowering for clamp on `f64` data using single vectors. It ensures GCC emits the right clamp-family instruction and manages tied, untied, awkward, and high-register operand placements without introducing unnecessary moves.

## Important APIs/Data Structures
- Macro harness: `TEST_UNIFORM_Z` with 4 named cases such as `clamp_f64_tied1, clamp_f64_tied2, clamp_f64_tied3, clamp_f64_untied`.
- Relevant intrinsics: `svclamp_f64, svclamp`.
- Expected asm mnemonics include `fclamp, ret, mov, movprfx`.

## Control Flow
For tuple files, each macro-expanded leaf function varies destination/source overlap and register placement across multiple tuple lanes; for the plain `clamp_f16/f32/f64` files, the cases focus on tied and untied uniform-vector forms. Validation is entirely through named asm regex blocks checked by `check-function-bodies`.

## Dependencies
- Depends on `test_sme2_acle.h` for the `TEST_UNIFORM_Z` or `TEST_XN_SINGLE` harness families.
- DejaGnu directives in the file include `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
This integrates ACLE clamp builtin lowering, overload resolution across integer/float/bfloat types, and the backend's register-allocation strategy for clamp-family instructions.

## Risks
The tests are strong on structural lowering but do not execute the clamp semantics. Regex-based checks can also be upset by harmless allocation or scheduling improvements.

## Test/Build Signals
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_UNIFORM_Z` across 4 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `fclamp, ret, mov, movprfx`.
