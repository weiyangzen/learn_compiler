# Research: sources/gcc/libbacktrace/allocfail.c

## Purpose
`allocfail.c` is a focused regression test that verifies `libbacktrace` remains robust when internal allocations fail. It creates a backtrace state, optionally injects a failure at a chosen allocation count, runs `backtrace_full`, and records whether unexpected errors or crashes occur.

## Important APIs/Data Structures
- External test-control hooks declared but not defined here:
  - `uint64_t get_nr_allocs(void)`
  - `void set_fail_at_alloc(uint64_t)`
  - `int at_fail_alloc_p(void)`
- Uses the public API:
  - `backtrace_create_state`
  - `backtrace_full`
- Uses global test scaffolding from `testlib.h`, notably `state` and `failures`.
- Local callbacks:
  - `error_callback_full`
  - `callback_full`

## Control Flow
- `main` optionally parses one numeric argument and configures the injected failure point with `set_fail_at_alloc`.
- It creates the shared `backtrace_state`; if that fails, the process exits based on the accumulated failure count rather than forcing failure.
- When `BACKTRACE_SUPPORTED` is enabled, `test1 -> f2 -> f3` creates a small stack to inspect and calls `backtrace_full`.
- `error_callback_full` treats an error that occurs exactly at the injected allocation failure as expected, resets failure injection with `set_fail_at_alloc(0)`, and suppresses counting it as a test failure. Any other callback invocation increments `callback_errors`.
- With no command-line argument, the program prints the total allocation count so `allocfail.sh` can know how many candidate failure points exist.

## Dependencies
- Includes `backtrace.h`, `backtrace-supported.h`, `filenames.h`, and `testlib.h`.
- Depends on the test harness supplying the allocation instrumentation hooks and shared globals.
- Uses `stdio`, `stdlib`, `string`, `unistd`, and `assert`/process support from the C library.

## Integration Points
- Built as the `allocfail` test binary by `Makefile.in`.
- Designed to be driven by `allocfail.sh`, which first runs it once to discover the allocation count and then reruns it with injected failures at selected indices.
- Exercises `backtrace_full` specifically, so it validates the library’s “degraded mode” behavior when file/line resolution cannot allocate memory.

## Risks
- The test assumes allocation failures are deterministic and countable, which depends on the instrumented allocator behaving consistently across runs.
- `atoi` silently accepts malformed numeric input, so bad arguments could be interpreted as `0` rather than rejected.
- Expected behavior is intentionally subtle: some allocation failures are acceptable so long as they do not turn into extra unexpected error callbacks.
- The test only checks one call shape (`backtrace_full` on a short stack), so other APIs may have different failure behavior.

## Test/Build Signals
- `Makefile.in` includes `allocfail` in `check_PROGRAMS` and `allocfail.sh` in `TESTS`, indicating this binary is part of the standard native test suite.
- The program’s default stdout/stderr behavior is itself a signal contract: it prints the allocation count when called without arguments and otherwise returns success or failure for one injection point.
- `BACKTRACE_SUPPORTED` gating shows the test is feature-sensitive and may compile yet skip substantive runtime checks on unsupported targets.
