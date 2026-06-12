# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/builtins/arith24.c

## Purpose
This TIC6x runtime test validates C6x intrinsic semantics by comparing builtin results against scalar expectations across representative inputs and shift/mask combinations.

## Important APIs/Data Structures
Functions under test: `main`. Target intrinsics/macros: `_abs2()`, `_add2()`, `_add4()`, `_attribute()`, `_avg2()`, `_avgu4()`, `_sadd2()`, `_saddu4()`. Notable typedefs/data layouts: `typedef short __v2hi __attribute ((vector_size(4)));`. State carriers/global data: `int a = 0x5000d000;`, `int b = 0xc0002000;`, `int c = 0x40009000;`, `int d = 0x80000001;`. Headers or helper sources: `c6x_intrinsics.h`.

## Control Flow
Execution is data-driven inside `main()`: the test iterates over representative inputs, invokes one or more C6x intrinsics, and compares each result against a scalar expression or constant oracle, aborting on the first mismatch.

## Dependencies
Source-level dependencies: `c6x_intrinsics.h`. Effective-target requirements: `ti_c64xp`.

## Integration Points
Harness mode is implicit; the file is consumed as a normal testsuite source or helper include without its own `dg-do` directive. Integration point: semantic coverage comes from `<c6x_intrinsics.h>`, so correctness depends on the frontend builtin declarations matching backend expansion semantics.

## Risks
These runtime tests assume intrinsic semantics identical to the scalar reference expressions; differences in saturation, sign extension, or undefined shift edges would require careful target-specific review.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Target gating: `ti_c64xp`.
