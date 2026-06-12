# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/math-round-run-2.c

## Purpose
- This is a run-time oracle test for `__builtin_round` under RISC-V vector execution. It fills arrays with representative edge cases, runs the macro-generated vector wrapper, and compares vector results against precomputed references.

## Important APIs/Data Structures
- The central API under test is `__builtin_round`.
- `TEST_UNARY_CALL` is the primary harness macro; from usage it appears to generate the vectorized unary loop body over the `in` and `out` arrays.
- `TEST_ASSERT` provides the result comparison helper for the output element type used by the file.
- `TEST_INIT` records per-case floating inputs, expected outputs, and case identifiers in the shared test arrays.
- `RUN_TEST` executes one case at a time through the generated unary kernel and validates `out` against `ref`.
- Important data structures are the file-scope arrays used as test fixtures: `in` (double), `out` (double), `ref` (double).

## Control Flow
- The main structure is table-driven: `9` `TEST_INIT`/`TEST_INIT_CVT` invocations seed fixture arrays, and `9` `RUN_TEST`/`RUN_TEST_CVT` invocations dispatch those cases through the generated vector entry point.

## Dependencies
- Direct include dependencies: `test-math.h`.
- Additional run or compile flags are injected through `dg-additional-options`: `-std=c99 -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`.
- Most executable structure comes from `test-math.h`; from call sites alone it clearly supplies the generated vector wrappers, initialization helpers, assertions, and rounding-mode helpers used here.

## Integration Points
- This file integrates with the testsuite as a `dg-do run` case. The generated vector wrapper from `test-math.h` is the unit under test, while scalar builtins or hard-coded sentinels provide the reference behavior.

## Risks
- The pervasive `-ffast-math` flag means the test is specifically about fast-math vector lowering; it does not guarantee the same instruction selection or edge-case behavior under strict IEEE modes.

## Test/Build Signals
- Additional execution or build flags: `-std=c99 -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`.
- Runtime coverage is case-based: the source defines `9` explicit fixtures and `9` runtime dispatches, with `ARRAY_SIZE` set to `128`.
