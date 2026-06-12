# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/math-lfloorf-rv64-run-0.c

## Purpose
- This is a run-time oracle test for `__builtin_lfloorf` under RISC-V vector execution. It fills arrays with representative edge cases, runs the macro-generated vector wrapper, and compares vector results against precomputed references.

## Important APIs/Data Structures
- The central API under test is `__builtin_lfloorf`.
- `TEST_UNARY_CALL_CVT` is the primary test harness macro; from call sites it is clear that it generates a vectorized wrapper converting from a floating input array into an integral output array.
- `TEST_ASSERT` provides the result comparison helper for the output element type used by the file.
- `TEST_INIT_CVT` records per-case floating inputs, expected converted outputs, and case identifiers in the shared test arrays.
- `RUN_TEST_CVT` executes one case at a time through the generated conversion kernel and validates `out` against `ref`.
- Important data structures are the file-scope arrays used as test fixtures: `in` (float), `out` (int64_t), `ref` (int64_t).

## Control Flow
- The main structure is table-driven: `31` `TEST_INIT`/`TEST_INIT_CVT` invocations seed fixture arrays, and `31` `RUN_TEST`/`RUN_TEST_CVT` invocations dispatch those cases through the generated vector entry point.

## Dependencies
- Direct include dependencies: `stdint-gcc.h`, `test-math.h`.
- Additional run or compile flags are injected through `dg-additional-options`: `-std=c99 -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`.
- Most executable structure comes from `test-math.h`; from call sites alone it clearly supplies the generated vector wrappers, initialization helpers, assertions, and rounding-mode helpers used here.

## Integration Points
- This file integrates with the testsuite as a `dg-do run` case. The generated vector wrapper from `test-math.h` is the unit under test, while scalar builtins or hard-coded sentinels provide the reference behavior.
- Its integration point is architecture-specific: the file is targeted at RV64 semantics, so wide integer destinations or widening conversions are part of the contract.

## Risks
- Several expectations are encoded as literal saturation sentinels such as `0x7fffffffffffffff`, `0x8000000000000000`; if GCC or the target runtime changes how out-of-range, NaN, or infinity conversions are represented, this test will fail even when the change is intentional.
- The pervasive `-ffast-math` flag means the test is specifically about fast-math vector lowering; it does not guarantee the same instruction selection or edge-case behavior under strict IEEE modes.

## Test/Build Signals
- Additional execution or build flags: `-std=c99 -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`.
- Runtime coverage is case-based: the source defines `31` explicit fixtures and `31` runtime dispatches, with `ARRAY_SIZE` set to `128`.
