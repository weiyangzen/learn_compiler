# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mul_2.c

## Purpose
Exercises the SVE lowering path for `mul_2.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O -msve-vector-bits=2048 -save-temps`.

## Important APIs/Data Structures
- Macros: `TEST_OP_IMM`, `TEST_OP`, `TEST_TYPE`.
- Assembly operations under test: `mul` (vector multiply).
- Attributes/signals in source: `vector_size(SIZE`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (16 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -msve-vector-bits=2048 -save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The main risk is that the test encodes a specific code-generation strategy, so backend refactors can change the observed assembly without changing correctness.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O -msve-vector-bits=2048 -save-temps`.
- Assembler checks: `mul` across 16 final scan directives.
