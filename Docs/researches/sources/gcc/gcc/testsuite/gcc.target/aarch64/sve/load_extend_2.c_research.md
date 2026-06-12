# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/load_extend_2.c

## Purpose
Verifies widening-load vectorization, checking that extending load forms are used instead of separate extend instructions when legal. Compilation is driven with `-O2 -ftree-vectorize`.

## Important APIs/Data Structures
- Macros: `TEST_LOOP`, `TEST_ALL`.
- Assembly operations under test: `ld1sb` (sign-extending byte load), `ld1sh` (sign-extending halfword load), `ld1sw` (sign-extending word load).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (7 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize`.
- Assembler checks: `ld1sb`, `ld1sh`, `ld1sw` across 7 final scan directives.
