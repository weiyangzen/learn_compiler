# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sel_b.c

## Purpose
Checks predicate selection lowering for `svsel_b`, ensuring the mask chooses between two predicate operands with a single `sel` instruction.

## Important APIs/Data Structures
- Exercises `svsel_b` and overloaded `svsel` on `svbool_t` values.
- Uses `TEST_UNIFORM_P` to cover tied-first, tied-second, and fully untied predicate destinations.

## Control Flow
- Three macro-generated functions differ only in which input aliases the destination.
- Each body should reduce to one predicate `sel` and a `ret`.

## Dependencies
- Depends on `test_sve_acle.h` predicate test macros.
- Validated by `check-function-bodies` regex matching in the GCC testsuite.

## Integration Points
- Covers the predicate-form ACLE selection intrinsic rather than vector data lanes.
- Ensures typed and overloaded spellings share identical backend lowering.

## Risks
- Predicate register allocation changes can reorder operands and invalidate tight regexes.
- Confusion between predicate and vector `sel` forms would compile but target the wrong register class.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: one predicate `sel p?.b, ...` per function body.
- Harness macros used: TEST_UNIFORM_P.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: sel_b_tied1, sel_b_tied2, sel_b_untied.
