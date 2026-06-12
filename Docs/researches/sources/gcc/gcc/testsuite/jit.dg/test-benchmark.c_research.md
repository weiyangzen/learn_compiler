# Research: sources/gcc/gcc/testsuite/jit.dg/test-benchmark.c

## Purpose
This testcase is a benchmark harness rather than a pure correctness test. It measures how long libgccjit takes to build and run a simple sum-of-squares function across optimization levels 0 through 3.

## Important APIs/Data Structures
- Opts out of default harness behavior with `TEST_ESCHEWS_SET_OPTIONS`, `TEST_ESCHEWS_TEST_JIT`, and `TEST_PROVIDES_MAIN`.
- Defines generated function `loop_test(int n)` using blocks for loop construction.
- Custom `test_jit` attaches a `gcc_jit_timer`, tunes options for benchmarking, and records phases `create_code`, `compile`, and `verify_code`.
- Uses POSIX timing via `times`, `sysconf(_SC_CLK_TCK)`, and `gcc_jit_timer_*` APIs.

## Control Flow
- `create_code` builds a classic loop that sums `i*i` for `i < n`.
- `verify_code` executes the generated function and checks the known result for `n = 100`.
- Custom `main` runs 100 iterations for each optimization level, prints timer output, reports aggregate elapsed times, and records a pass if all iterations survive.

## Dependencies
- Depends on libgccjit timer support, `harness.h` helpers like `test` and `extract_progname`, and POSIX time facilities.
- Not intended for file-output mode.

## Integration Points
- Bridges correctness and performance: it still verifies semantics, but the main product is timing information.
- Useful for detecting pathological compile-time regressions across optimization levels.

## Risks
- Benchmark timings are noisy and environment-dependent, so they are informative rather than strict assertions.
- Custom harness logic means changes to shared harness behavior may not automatically propagate here.

## Test/Build Signals
- Success means all iterations at all optimization levels compile and execute correctly.
- Timer output and summary notes are secondary performance signals; the formal pass is survival plus correct `loop_test` result.
