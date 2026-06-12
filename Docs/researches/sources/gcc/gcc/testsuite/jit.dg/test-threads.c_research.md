# Research: sources/gcc/gcc/testsuite/jit.dg/test-threads.c
## Purpose
Runs the non-failing JIT tests in parallel threads to shake out thread-safety and shared-state issues in libgccjit and the surrounding harness.

## Important APIs/Data Structures
Defines thread-safe wrappers for `pass`, `fail`, and `note` using a global `pthread_mutex_t`. Uses `struct thread_data` to bind a `pthread_t` to a `testcase`, pulls in `all-non-failing-tests.h`, and overrides the default harness flow with a custom `main`.

## Control Flow
Each thread repeatedly acquires a fresh JIT context, applies `set_options`, invokes the testcase’s `create_code` hook, compiles, invokes the testcase’s `verify_code` hook, and releases context and result. `main` allocates one thread per testcase, starts them all, waits for them to join, and then prints aggregated totals.

## Dependencies
Depends on `pthread.h`, `harness.h`, and the combined testcase list from `all-non-failing-tests.h`.

## Integration Points
This file is an orchestration-level integration test spanning libgccjit context lifecycle, testcase hooks, and dejagnu reporting under concurrent execution.

## Risks
The file explicitly notes that individual tests are not thread-safe, so only per-testcase parallelism is used. Shared global state in libgccjit, the harness, or host callbacks can still race and produce flaky failures.

## Test/Build Signals
Signals are successful completion of repeated compile/verify cycles across all spawned threads and clean aggregated totals from the harness.
