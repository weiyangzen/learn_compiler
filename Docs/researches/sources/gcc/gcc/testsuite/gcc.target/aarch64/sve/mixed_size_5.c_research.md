# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mixed_size_5.c

## Purpose
Exercises the SVE lowering path for `mixed_size_5.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O2 -ftree-vectorize -fno-tree-loop-distribute-patterns -msve-vector-bits=512`.

## Important APIs/Data Structures
- Macros: `TEST_LOOP`, `TEST_ALL`.
- Assembly operations under test: `st1b` (byte store), `st1h` (halfword store), `st1w` (word store), `ld1h` (halfword SVE load), `ld1w` (word SVE load), `ld1d` (doubleword SVE load), `st1d` (doubleword store).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (12 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -fno-tree-loop-distribute-patterns -msve-vector-bits=512`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize -fno-tree-loop-distribute-patterns -msve-vector-bits=512`.
- Assembler checks: `st1b`, `st1h`, `st1w`, `ld1h`, `ld1w`, `ld1d`, `st1d` across 12 final scan directives.
