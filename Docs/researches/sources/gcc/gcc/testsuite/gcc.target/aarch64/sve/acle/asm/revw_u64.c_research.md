# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/revw_u64.c

## Purpose
Checks that `revw_u64` lowers to the SVE `revw` instruction and preserves the operand-tying behavior expected for unsigned 64-bit int.

## Important APIs/Data Structures
- Exercises `svrevw_m` and overloaded `svrevw_u64_m`.
- Uses `TEST_UNIFORM_Z` to synthesize functions that return the updated predicate or vector register.

## Control Flow
- The file enumerates `_m`, `_z`, and `_x` forms for `svrevw` using tied/untied source-destination combinations.
- Merged and zeroing forms use `movprfx` when the destination must be seeded before the `revw` instruction; the straight `_x` tied path can issue `revw` directly.

## Dependencies
- Depends on `test_sve_acle.h` for the test function generators and attribute plumbing.
- Consumed by GCC dejagnu infrastructure through `check-function-bodies` regex matching.

## Integration Points
- Validates AArch64 SVE ACLE lowering for data-reversal operations on unsigned 64-bit int.
- Confirms the overloaded intrinsic names map to the same code generation as the fully typed spellings.

## Risks
- Register allocator changes around tied operands can introduce extra `mov`/`movprfx` noise and break the expected patterns.
- An incorrect element-width selection would still compile but emit the wrong `revw` lane suffix, which this file is designed to catch.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: `revw` is the dominant opcode in every checked body.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: revw_u64_m_tied12, revw_u64_m_tied1, revw_u64_m_tied2, revw_u64_m_untied, revw_u64_z_tied1, revw_u64_z_untied, ....
