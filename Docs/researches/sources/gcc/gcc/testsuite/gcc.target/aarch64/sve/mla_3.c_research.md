# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mla_3.c

## Purpose
Exercises the SVE lowering path for `mla_3.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `compile`. Compilation is driven with `-O2 -msve-vector-bits=256 -march=armv8.2-a+sve -fdump-tree-optimized`.

## Important APIs/Data Structures
- Defined entry points/helpers: `f1`, `g1`, `f2`, `g2`, `f3`, `g3`.
- Attributes/signals in source: `vector_size(32`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -msve-vector-bits=256 -march=armv8.2-a+sve -fdump-tree-optimized`.

## Integration Points
- Integration happens through DejaGNU directives that compile, assemble, or run this translation unit inside the GCC testsuite.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O2 -msve-vector-bits=256 -march=armv8.2-a+sve -fdump-tree-optimized`.
