# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/builtins/extclr.c

## Purpose
This TIC6x runtime test validates C6x intrinsic semantics by comparing builtin results against scalar expectations across representative inputs and shift/mask combinations.

## Important APIs/Data Structures
Functions under test: `main`. Target intrinsics/macros: `_clrr()`, `_extr()`, `_extru()`. State carriers/global data: `int vals[N] = { 0, 0xffffffff, 0x89abcdef, 0xdeadbeef };`, `int v = vals[i];`, `unsigned int uv = v;`, `mask <<= shf1;`. Headers or helper sources: `c6x_intrinsics.h`.

## Control Flow
Execution is data-driven inside `main()`: the test iterates over representative inputs, invokes one or more C6x intrinsics, and compares each result against a scalar expression or constant oracle, aborting on the first mismatch.

## Dependencies
Source-level dependencies: `c6x_intrinsics.h`.

## Integration Points
Harness mode is implicit; the file is consumed as a normal testsuite source or helper include without its own `dg-do` directive. Integration point: semantic coverage comes from `<c6x_intrinsics.h>`, so correctness depends on the frontend builtin declarations matching backend expansion semantics.

## Risks
These runtime tests assume intrinsic semantics identical to the scalar reference expressions; differences in saturation, sign extension, or undefined shift edges would require careful target-specific review.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution.
