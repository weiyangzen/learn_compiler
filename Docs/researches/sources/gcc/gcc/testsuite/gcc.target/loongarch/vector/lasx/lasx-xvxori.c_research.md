# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvxori.c

## Purpose
This file validates the LASX immediate-XOR intrinsic `__lasx_xvxori_b`, which applies an 8-bit immediate to every byte lane. The test ensures byte replication of the immediate and correct XOR semantics on varied inputs.

## Important APIs/Data Structures
- `__m256i` is used for all effective operand and result storage.
- `__lasx_xvxori_b` is the intrinsic under test.
- `ASSERTEQ_64` checks the computed vector against constant expectations.

## Control Flow
- `main` initializes a source vector, computes an expected result for a chosen immediate, invokes `__lasx_xvxori_b`, and asserts equality.
- Multiple immediates are exercised, including values that flip many bits and values applied to zero and all-ones inputs.
- The function returns `0` after the final successful comparison.

## Dependencies
- `<lasxintrin.h>` for the immediate XOR intrinsic.
- `../simd_correctness_check.h` for the equality macros.
- `-mlasx -w -fno-strict-aliasing`.

## Integration Points
- Runtime intrinsic test in the LASX testsuite cluster.
- Specifically guards immediate operand handling, which is a distinct lowering path from register-register XOR.
- Complements `lasx-xvxor.c` by covering the immediate encoding form.

## Risks
- Immediate semantics are only sampled for selected constants, not all 256 byte-immediate values.
- Raw hexadecimal expectations make the test compact but harder to review.
- The vector seeding style assumes a stable object representation and relaxed aliasing rules.

## Test/Build Signals
- Built as an execute test with LASX enabled.
- Pass condition is no `ASSERTEQ_64` failure and a zero exit code.
- No `scan-assembler` directives are present.
