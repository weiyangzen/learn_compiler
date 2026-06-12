# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/nlogical_1.c

## Purpose
Exercises the SVE lowering path for `nlogical_1.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O3 --save-temps`.

## Important APIs/Data Structures
- Macros: `DO_VNLOGICAL`, `TEST_ALL`.
- Assembly operations under test: `not` (bitwise NOT), `bic` (bit clear).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 2 explicit loops that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (5 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The main risk is that the test encodes a specific code-generation strategy, so backend refactors can change the observed assembly without changing correctness.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O3 --save-temps`.
- Assembler checks: `not`, `bic` across 5 final scan directives.
