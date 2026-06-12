# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-4.c

## Purpose
This threaded runtime test checks that compound assignments and increment/decrement on `_Atomic` objects behave correctly under contention. Rather than testing a single operator, it mass-produces many two-thread races and verifies the final value after both threads perform the same number of updates.

## Important APIs/Data Structures
- `Macro `TEST_FUNCS` generates one atomic variable, one worker thread, and one checker function per operation/type pair.`
- `Thread coordination uses `pthread_create`, `pthread_join`, `sched_yield`, and `_Atomic bool thread_ready`.`
- `Generated tests cover additive, subtractive, increment/decrement, and multiplicative updates for integer, floating, and complex-like forms.`

## Control Flow
For each generated testcase, a worker thread spins through `ITER_COUNT` atomic updates while the main thread performs the same updates interleaved with `sched_yield`. After `pthread_join`, the generated `test_main_*` function compares the shared variable against the mathematically expected final value and reports failure if the atomic update sequence lost an operation.

## Dependencies
Headers/modules used directly: `<stdint.h>`, `<pthread.h>`, `<stdbool.h>`, `<stdio.h>`, `<stdlib.h>` Target/runtime gating comes from `dg-require-effective-target pthread `. Important harness options: `dg-options "-std=c11 -pedantic-errors -pthread -U_POSIX_C_SOURCE -D_POSIX_C_SOURCE=200809L" `, `dg-additional-options "-D_XOPEN_SOURCE=600" { target *-*-solaris2* `, `dg-additional-options "-D_HPUX_SOURCE" { target *-*-hpux* `.

## Integration Points
The file is a high-level test of GCC's implementation strategy for atomic compound assignment, especially compare-exchange loops emitted for language-level operators. It also depends on pthread support and the testsuite's effective-target gating for threaded execution. The opening source comment frames the testcase as: Test for _Atomic in C11.  Test that compare-and-exchange is operating properly when operations on the same variable are carried out in two threads..

## Risks
Threaded tests can expose backend or libatomic correctness bugs that single-threaded tests miss. They are also more sensitive to weak targets, scheduling behavior, and floating-type lowering details.

## Test/Build Signals
The primary harness mode is `dg-do run `.
