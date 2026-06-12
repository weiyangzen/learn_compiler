# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/loop_add_4.c

## Purpose
Exercises simple loop-add vectorization patterns and, for `_run` companions, validates the compiled code on hardware. The active DejaGNU mode is `compile`. Compilation is driven with `-O2 -ftree-vectorize -msve-vector-bits=scalable`.

## Important APIs/Data Structures
- Macros: `LOOP`, `TEST_TYPE`, `TEST_ALL`.
- Assembly operations under test: `index` (induction vector generation), `ld1b` (byte SVE load), `st1b` (byte store), `incb` (byte induction increment), `decb` (byte induction decrement), `add` (vector addition), `ld1h` (halfword SVE load), `st1h` (halfword store), `dech` (halfword induction decrement), `inch` (halfword induction increment), ....
- Attributes/signals in source: `noinline, noclone`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (55 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -msve-vector-bits=scalable`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The main risk is that the test encodes a specific code-generation strategy, so backend refactors can change the observed assembly without changing correctness.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O2 -ftree-vectorize -msve-vector-bits=scalable`.
- Assembler checks: `index`, `ld1b`, `st1b`, `incb`, `decb`, `add`, `ld1h`, `st1h`, ... across 55 final scan directives.
