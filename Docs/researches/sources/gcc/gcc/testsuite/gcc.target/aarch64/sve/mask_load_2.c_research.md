# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_load_2.c

## Purpose
Exercises masked SVE vectorization for the `mask_load` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `compile`. Compilation is driven with `-march=armv8-a+sve -msve-vector-bits=128 -O3`.

## Important APIs/Data Structures
- Defined entry points/helpers: `loop`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- It contains 1 explicit conditional branch that drive predication, masking, or select-style lowering.
- Final `scan-assembler` directives (2 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-march=armv8-a+sve -msve-vector-bits=128 -O3`.

## Integration Points
- Integration happens through DejaGNU directives that compile, assemble, or run this translation unit inside the GCC testsuite.

## Risks
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `compile`.
- Options: `-march=armv8-a+sve -msve-vector-bits=128 -O3`.
