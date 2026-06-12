# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rev_u16.c

## Purpose
Checks that `rev_u16` lowers to the SVE `rev` instruction and preserves the operand-tying behavior expected for unsigned 16-bit int.

## Important APIs/Data Structures
- Exercises `svrev` and overloaded `svrev_u16`.
- Uses `TEST_UNIFORM_Z` to synthesize functions that return the updated predicate or vector register.

## Control Flow
- Two straight-line test functions cover tied and untied operand placement for `rev` on unsigned 16-bit int.
- The regex comments require a single `rev` instruction followed by `ret`, with no setup moves in the untied case.

## Dependencies
- Depends on `test_sve_acle.h` for the test function generators and attribute plumbing.
- Consumed by GCC dejagnu infrastructure through `check-function-bodies` regex matching.

## Integration Points
- Validates AArch64 SVE ACLE lowering for data-reversal operations on unsigned 16-bit int.
- Confirms the overloaded intrinsic names map to the same code generation as the fully typed spellings.

## Risks
- Register allocator changes around tied operands can introduce extra `mov`/`movprfx` noise and break the expected patterns.
- An incorrect element-width selection would still compile but emit the wrong `rev` lane suffix, which this file is designed to catch.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: `rev` is the dominant opcode in every checked body.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: rev_u16_tied1, rev_u16_untied.
