# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/logical_unpacked_eor_6.c

## Purpose
Checks mixed-width logical lowering where narrow inputs are widened, combined, and then stored in a wider destination type. Compilation is driven with `-O3 -msve-vector-bits=256`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f`.
- Assembly operations under test: `ld1h` (halfword SVE load), `ld1b` (byte SVE load), `uxtb` (zero extend byte), `eor` (bitwise XOR), `uxth` (zero extend halfword), `st1d` (doubleword store).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 1 explicit loop that supply the vectorizer or code-generation pattern under test.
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
- Assembler checks: `ld1h`, `ld1b`, `uxtb`, `eor`, `uxth`, `st1d` across 6 final scan directives.
