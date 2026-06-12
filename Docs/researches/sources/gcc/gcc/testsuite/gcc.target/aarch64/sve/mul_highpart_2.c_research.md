# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mul_highpart_2.c

## Purpose
Exercises the SVE lowering path for `mul_highpart_2.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.

## Important APIs/Data Structures
- Macros: `DEF_LOOP`, `TEST_ALL`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Integration happens through DejaGNU directives that compile, assemble, or run this translation unit inside the GCC testsuite.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.
