# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/nopeel_1.c

## Purpose
Exercises the SVE lowering path for `nopeel_1.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O2 -ftree-vectorize -msve-vector-bits=256`.

## Important APIs/Data Structures
- Macros: `TEST`.
- Assembly operations under test: `whilelo` (predicated loop guard).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 2 explicit loops that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (5 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -msve-vector-bits=256`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize -msve-vector-bits=256`.
- Assembler checks: `whilelo` across 5 final scan directives.
