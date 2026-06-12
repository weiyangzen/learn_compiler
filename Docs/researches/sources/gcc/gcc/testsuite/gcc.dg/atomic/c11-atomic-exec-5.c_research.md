# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-5.c

## Purpose
This threaded runtime regression test checks that GCC's implementation of atomic compound assignment preserves the correct floating-point exception state even when the operation is retried internally. Its target is the compare-exchange loop used for language-level atomics under contention.

## Important APIs/Data Structures
- `Macro `TEST_FUNCS` generates paired threads that mutate one atomic floating-point object while sampling floating-point exception flags.`
- ``fenv.h` APIs `feclearexcept`, `feraiseexcept`, and `fetestexcept`.`
- `Contended atomic compound assignments over `float`, `_Complex float`, and some integer destinations with floating operands.`

## Control Flow
One thread alternates the atomic variable between two values while the main thread repeatedly clears and raises baseline exceptions, performs the atomic operation, then checks whether the resulting exception mask matches the operand value that actually won. The generated `test_main_*` helpers count pass/fail cases and return nonzero on any mismatch.

## Dependencies
Headers/modules used directly: `<fenv.h>`, `<float.h>`, `<pthread.h>`, `<stdbool.h>`, `<stdio.h>`, `<stdlib.h>` Target/runtime gating comes from `dg-require-effective-target fenv_exceptions `, `dg-require-effective-target pthread `. Important harness options: `dg-options "-std=c11 -pedantic-errors -pthread -U_POSIX_C_SOURCE -D_POSIX_C_SOURCE=200809L" `, `dg-add-options ieee `, `dg-additional-options "-mfp-trap-mode=sui" { target alpha*-*-* `, `dg-additional-options "-D_XOPEN_SOURCE=600" { target *-*-solaris2* `.

## Integration Points
The testcase connects C11 atomic lowering with the floating-point environment model and requires both pthreads and trap-capable `fenv` support. It is a good cross-check that internal retries do not leak stale exception flags. The opening source comment frames the testcase as: Test for _Atomic in C11.  Test floating-point exceptions for compound assignment are consistent with result (so that if multiple iterations of the compare-and-exchange loop are needed, exceptions get properly cleared)..

## Risks
This file is inherently platform-sensitive because floating-point exception behavior varies by target and runtime support. It is also brittle against implementation changes in the CAS retry loop or exception-clearing strategy.

## Test/Build Signals
The primary harness mode is `dg-do run `.
