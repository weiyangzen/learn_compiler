# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_gather_load_8.c

## Purpose
Exercises masked SVE vectorization for the `mask_gather_load` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `compile`. Compilation is driven with `-O3 -fno-vect-cost-model`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f1`, `f2`, `f3`, `f4`.
- Assembly operations under test: `ld1w` (word SVE load), `ld1d` (doubleword SVE load).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 4 explicit loops that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 -fno-vect-cost-model`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O3 -fno-vect-cost-model`.
- Assembler checks: `ld1w`, `ld1d` across 4 final scan directives.
