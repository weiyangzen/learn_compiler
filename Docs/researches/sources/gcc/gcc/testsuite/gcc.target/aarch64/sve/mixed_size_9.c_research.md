# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mixed_size_9.c

## Purpose
Exercises the SVE lowering path for `mixed_size_9.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O2 -ftree-vectorize -fno-vect-cost-model -msve-vector-bits=256`.

## Important APIs/Data Structures
- Macros: `N`.
- Defined entry points/helpers: `f2`.
- Assembly operations under test: `mov` (move).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (2 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -fno-vect-cost-model -msve-vector-bits=256`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize -fno-vect-cost-model -msve-vector-bits=256`.
- Assembler checks: `mov` across 2 final scan directives.
