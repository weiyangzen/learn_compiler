# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_load_slp_1.c

## Purpose
Exercises masked SVE vectorization for the `mask_load` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `compile`. Compilation is driven with `-O2 -ftree-vectorize --param aarch64-vect-compare-costs=0`.

## Important APIs/Data Structures
- Macros: `MASK_SLP_2`, `MASK_SLP_4`, `MASK_SLP_8`, `MASK_SLP_FAIL`.
- Assembly operations under test: `ld2w` (2-way structured word load), `st2w` (2-way structured word store), `ld1w` (word SVE load), `st1w` (word store).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 4 explicit loops that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize --param aarch64-vect-compare-costs=0`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O2 -ftree-vectorize --param aarch64-vect-compare-costs=0`.
- Assembler checks: `ld2w`, `st2w`, `ld1w`, `st1w` across 4 final scan directives.
