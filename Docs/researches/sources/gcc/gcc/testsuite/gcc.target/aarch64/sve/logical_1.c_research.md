# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/logical_1.c

## Purpose
Stresses logical-immediate selection for SVE operations across many constants, verifying which values are encoded directly and which are not. The active DejaGNU mode is `assemble`. Compilation is driven with `-O3 --save-temps`.

## Important APIs/Data Structures
- Macros: `DO_CONSTANT`, `DO_LOGICAL_OPS_BRIEF`, `DO_LOGICAL_OPS`.
- Assembly operations under test: `and` (bitwise AND), `orr` (bitwise OR), `eor` (bitwise XOR).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (185 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Immediate-encoding coverage is intentionally brittle: a legal change in constant canonicalization may require scan-regex updates.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O3 --save-temps`.
- Assembler checks: `and`, `orr`, `eor` across 185 final scan directives.
