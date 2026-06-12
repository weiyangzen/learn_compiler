# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_struct_store_1.c

## Purpose
Exercises masked SVE vectorization for the `mask_struct_store` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `compile`. Compilation is driven with `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.

## Important APIs/Data Structures
- Macros: `TEST_LOOP`, `TEST2`, `TEST1`, `TEST`.
- Assembly operations under test: `st2b` (2-way structured byte store), `st2h` (2-way structured halfword store), `st2w` (2-way structured word store), `st2d` (2-way structured doubleword store).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- It contains 1 explicit conditional branch that drive predication, masking, or select-style lowering.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.

## Integration Points
- Macro expansion fans out into many type and mask combinations, so one source file covers a broad matrix of vectorizer decisions with a single pattern definition.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.
- Assembler checks: `st2b`, `st2h`, `st2w`, `st2d` across 4 final scan directives.
