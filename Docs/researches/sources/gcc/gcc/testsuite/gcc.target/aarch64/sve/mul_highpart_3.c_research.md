# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mul_highpart_3.c

## Purpose
Exercises the SVE lowering path for `mul_highpart_3.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O -msve-vector-bits=2048 -save-temps`.

## Important APIs/Data Structures
- Macros: `TEST_OP`, `TEST_TYPE`.
- Attributes/signals in source: `vector_size(SIZE`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (6 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -msve-vector-bits=2048 -save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Integration happens through DejaGNU directives that compile, assemble, or run this translation unit inside the GCC testsuite.

## Risks
- The main risk is that the test encodes a specific code-generation strategy, so backend refactors can change the observed assembly without changing correctness.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O -msve-vector-bits=2048 -save-temps`.
