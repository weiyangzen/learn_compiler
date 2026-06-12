# Research: sources/gcc/libbacktrace/test_format.c

## Purpose
Provides a minimal link-and-startup test for the externally visible libbacktrace API surface.

## Important APIs and Data Structures
- `main` only calls `backtrace_create_state`.
- Reuses global `state` and `failures` declarations from `testlib.h`.

## Control Flow
The program creates a backtrace state using the executable name from `argv[0]` and then exits based on the shared `failures` counter, which only changes if the constructor error callback terminates or some future expansion adds checks.

## Dependencies
Depends on public headers `backtrace.h`, `backtrace-supported.h`, and test support from `testlib.h`.

## Integration Points
This file is useful as a format-agnostic smoke test: it confirms that the library can be constructed and linked without pulling in deeper frame-walking logic.

## Risks
The test is intentionally shallow, so it does not verify actual backtrace generation or symbol resolution. It mainly catches API or build breakage rather than semantic regressions.

## Test/Build Signals
Successful execution implies constructor availability and a working test harness. Failures likely come from startup-time configuration or linkage issues instead of runtime tracing logic.
