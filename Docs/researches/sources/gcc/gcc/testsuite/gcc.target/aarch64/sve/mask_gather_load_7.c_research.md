# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_gather_load_7.c

## Purpose
Exercises masked SVE vectorization for the `mask_gather_load` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `assemble`. Compilation is driven with `-O2 -ftree-vectorize -ffast-math --save-temps --param aarch64-vect-compare-costs=0`.

## Important APIs/Data Structures
- Macros: `TEST_LOOP`, `TEST32`, `TEST64`, `TEST_ALL`.
- Assembly operations under test: `ld1h` (halfword SVE load), `ld1w` (word SVE load), `ld1d` (doubleword SVE load).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- It contains 1 explicit conditional branch that drive predication, masking, or select-style lowering.
- Final `scan-assembler` directives (9 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -ffast-math --save-temps --param aarch64-vect-compare-costs=0`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O2 -ftree-vectorize -ffast-math --save-temps --param aarch64-vect-compare-costs=0`.
- Assembler checks: `ld1h`, `ld1w`, `ld1d` across 9 final scan directives.
