# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/rlimit-mmap-test-1.c

## Purpose
Check that we properly report mmap failure. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal.

## Important APIs and Data Structures
- Functions under test: `main`.
- Headers pulled in by the test: `stdlib.h`, `assert.h`, `sys/time.h`, `sys/resource.h`.
- Named types or declarations that carry the scenario: `struct rlimit`.
- File-scope state worth noticing: `static volatile void *x;`.

## Control Flow
Execution is intentionally small and usually funnels through `main`, with the test succeeding only when ASan reports the expected runtime condition or stack trace pattern.

## Dependencies
- Direct source dependencies: `stdlib.h`, `assert.h`, `sys/time.h`, `sys/resource.h`.
- Target gating matters: `/* { dg-do run { target setrlimit } } */`; `/* { dg-skip-if "" { *-*-* } { "*" } { "-O0" } } */`; `/* { dg-require-effective-target hw } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/rlimit-mmap-test-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "ERROR: Failed to mmap" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.
- Optimization level is part of the scenario, so harmless-looking scheduling or folding changes can invalidate the expected signal.

## Test and Build Signals
- Harness mode: `run`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "ERROR: Failed to mmap" } */`.
- Target gating: `/* { dg-do run { target setrlimit } } */`; `/* { dg-skip-if "" { *-*-* } { "*" } { "-O0" } } */`; `/* { dg-require-effective-target hw } */`.
