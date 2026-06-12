# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mixed_size_7.c

## Purpose
Exercises the SVE lowering path for `mixed_size_7.c` and validates the expected instruction selection or ABI behavior. Compilation is driven with `-O2 -ftree-vectorize -msve-vector-bits=256 -fno-vect-cost-model`.

## Important APIs/Data Structures
- Macros: `N`.
- Defined entry points/helpers: `main1`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -msve-vector-bits=256 -fno-vect-cost-model`.

## Integration Points
- Integration happens through DejaGNU directives that compile, assemble, or run this translation unit inside the GCC testsuite.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.

## Test/Build Signals
- Options: `-O2 -ftree-vectorize -msve-vector-bits=256 -fno-vect-cost-model`.
