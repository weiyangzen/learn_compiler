# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-complit-4.c

## Purpose
Test C23 storage class specifiers in compound literals.  Thread-local. This is a runtime-backed `gnu23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Included headers or local fixtures: `<pthread.h>`.
- Key functions or symbols touched by the file: `abort`, `exit`, `thread_addr`, `thread_fn`, `main`, `pthread_create`, `pthread_join`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
Headers or local include files: `<pthread.h>`. Target availability gates are explicit: `pthread_h`, `pthread`, `tls_runtime`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-pthread`, `-std=gnu23`, `-pedantic-errors`, `dg-add-options:tls`. Execution or semantic checks rely on external entry points and builtins including `abort`, `exit`, `pthread_create`, `pthread_join`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `gnu23` semantics.

## Risks
Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-pthread -std=gnu23 -pedantic-errors`.
- Effective-target option bundles: `tls`.
- Target gates: `pthread_h`, `pthread`, `tls_runtime`.
- Includes: `<pthread.h>`.
- Runtime entry point present: `main`.
