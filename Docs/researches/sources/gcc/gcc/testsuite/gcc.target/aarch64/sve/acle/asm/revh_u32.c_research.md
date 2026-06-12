# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/revh_u32.c

## Purpose
Checks that `revh_u32` lowers to the SVE `revh` instruction and preserves the operand-tying behavior expected for unsigned 32-bit int.

## Important APIs/Data Structures
- Exercises `svrevh_m` and overloaded `svrevh_u32_m`.
- Uses `TEST_UNIFORM_Z` to synthesize functions that return the updated predicate or vector register.

## Control Flow
- The file enumerates `_m`, `_z`, and `_x` forms for `svrevh` using tied/untied source-destination combinations.
- Merged and zeroing forms use `movprfx` when the destination must be seeded before the `revh` instruction; the straight `_x` tied path can issue `revh` directly.

## Dependencies
- Depends on `test_sve_acle.h` for the test function generators and attribute plumbing.
- Consumed by GCC dejagnu infrastructure through `check-function-bodies` regex matching.

## Integration Points
- Validates AArch64 SVE ACLE lowering for data-reversal operations on unsigned 32-bit int.
- Confirms the overloaded intrinsic names map to the same code generation as the fully typed spellings.

## Risks
- Register allocator changes around tied operands can introduce extra `mov`/`movprfx` noise and break the expected patterns.
- An incorrect element-width selection would still compile but emit the wrong `revh` lane suffix, which this file is designed to catch.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: `revh` is the dominant opcode in every checked body.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: revh_u32_m_tied12, revh_u32_m_tied1, revh_u32_m_tied2, revh_u32_m_untied, revh_u32_z_tied1, revh_u32_z_untied, ....
