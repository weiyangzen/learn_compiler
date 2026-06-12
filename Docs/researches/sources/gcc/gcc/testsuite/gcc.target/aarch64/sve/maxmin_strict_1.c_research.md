# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/maxmin_strict_1.c

## Purpose
Checks vectorization of min/max idioms and the exact lowering expected under the file’s arithmetic or floating-point semantics. The active DejaGNU mode is `compile`. Compilation is driven with `-O2 -ftree-vectorize`.

## Important APIs/Data Structures
- Macros: `NUM_ELEMS`, `DEF_MAXMIN`, `TEST_ALL`.
- Assembly operations under test: `fmaxnm` (floating maxnum), `fminnm` (floating minnum).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<math.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O2 -ftree-vectorize`.
- Assembler checks: `fmaxnm`, `fminnm` across 4 final scan directives.
