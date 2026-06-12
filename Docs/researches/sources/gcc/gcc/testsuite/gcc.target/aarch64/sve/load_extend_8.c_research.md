# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/load_extend_8.c

## Purpose
Verifies widening-load vectorization, checking that extending load forms are used instead of separate extend instructions when legal. Compilation is driven with `-O2 -ftree-vectorize -msve-vector-bits=512`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f1`.
- Assembly operations under test: `ld1sb` (sign-extending byte load), `ld1h` (halfword SVE load), `ld1d` (doubleword SVE load), `add` (vector addition), `sxth` (sign extend halfword).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
- Final `scan-assembler` directives (8 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -msve-vector-bits=512`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize -msve-vector-bits=512`.
- Assembler checks: `ld1sb`, `ld1h`, `ld1d`, `add`, `sxth` across 8 final scan directives.
