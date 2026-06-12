# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mixed_size_8.c

## Purpose
Exercises the SVE lowering path for `mixed_size_8.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O2 -msve-vector-bits=512`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f1`, `f2`.
- Assembly operations under test: `ld1w` (word SVE load), `index` (induction vector generation), `st1w` (word store).
- Attributes/signals in source: `vector_size(64`, `vector_size(32`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (3 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -msve-vector-bits=512`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.

## Test/Build Signals
- Options: `-O2 -msve-vector-bits=512`.
- Assembler checks: `ld1w`, `index`, `st1w` across 3 final scan directives.
