# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/set4_u16.c

## Purpose
Checks tuple lane replacement for `set4_u16`, ensuring GCC updates exactly one lane of a svu16x4_t aggregate and leaves the other lanes untouched.

## Important APIs/Data Structures
- Exercises typed intrinsics such as `svset4` alongside overloaded `svset4`/`svset` entry points.
- Uses `TEST_SET` to model tuple values returned in consecutive Z or P registers.

## Control Flow
- The file is partitioned by lane index `0..3` and by whether the destination tuple starts in a high register group or aliases the input tuple registers.
- Each generated function performs a sequence of register moves that copy untouched tuple lanes and overwrite exactly the selected lane with the new scalar vector/predicate input.

## Dependencies
- Depends on `test_sve_acle.h` tuple helper macros, especially `TEST_SET`/`TEST_SET_B` defined in the shared harness chain.
- Uses dejagnu `check-function-bodies` comments as the build-time oracle for exact register movement.

## Integration Points
- Exercises the ACLE tuple ABI contract where multi-register tuple values are returned in consecutive architectural registers.
- Provides lane-specific coverage for `set4` on unsigned 16-bit int tuple lanes in sv4-style aggregate vectors.

## Risks
- Tuple register packing is fragile; an ABI or register allocation regression can update the wrong lane while still compiling cleanly.
- The regexes intentionally ignore some move register numbers in high-register cases, but they still assume the tuple lane ordering remains stable.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: only the selected lane register in the 4-tuple is replaced; other lanes are copied through `mov`.
- Harness macros used: TEST_SET.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: set4_u16_z24_0, set4_u16_z24_1, set4_u16_z24_2, set4_u16_z24_3, set4_u16_z4_0, set4_u16_z4_1, ....
