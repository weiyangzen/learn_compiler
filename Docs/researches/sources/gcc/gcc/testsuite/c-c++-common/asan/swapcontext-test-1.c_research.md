# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/swapcontext-test-1.c

## Purpose
Check that ASan plays well with easy cases of makecontext/swapcontext. The test is expected to execute under DejaGnu rather than only compile.

## Important APIs and Data Structures
- Functions under test: `Child`, `Run`, `main`.
- Headers pulled in by the test: `stdio.h`, `ucontext.h`, `unistd.h`.
- File-scope state worth noticing: `ucontext_t orig_context;`; `ucontext_t child_context;`; `volatile int zero = 0;`.

## Control Flow
Execution enters `main`, calls `Run` twice with different modes, switches into `Child` via `makecontext`/`swapcontext`, and then touches the child stack again to verify ASan unpoisoning behavior after returning or swapping back.

## Dependencies
- Direct source dependencies: `stdio.h`, `ucontext.h`, `unistd.h`.
- Target gating matters: `/* { dg-do run { target swapcontext } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/swapcontext-test-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-output "WARNING: ASan doesn't fully support makecontext/swapcontext.*" } */`; `/* { dg-output "Test1 passed.*" } */`; `/* { dg-output "Test2 passed.*" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `run`.
- Failure/output expectations: `/* { dg-output "WARNING: ASan doesn't fully support makecontext/swapcontext.*" } */`; `/* { dg-output "Test1 passed.*" } */`; `/* { dg-output "Test2 passed.*" } */`.
- Target gating: `/* { dg-do run { target swapcontext } } */`.
