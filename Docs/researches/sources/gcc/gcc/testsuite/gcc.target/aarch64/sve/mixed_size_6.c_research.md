# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mixed_size_6.c

## Purpose
Exercises the SVE lowering path for `mixed_size_6.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O3 -msve-vector-bits=256`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f1`, `f2`, `f3`.
- Assembly operations under test: `index` (induction vector generation).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 3 explicit loops that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (6 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 -msve-vector-bits=256`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Options: `-O3 -msve-vector-bits=256`.
- Assembler checks: `index` across 6 final scan directives.
