# Research: sources/gcc/gcc/testsuite/g++.dg/asan/sanitizer_pthread_wrappers.h

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `sanitizer_pthread_wrappers` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `===-- sanitizer_pthread_wrappers.h ----------------------------*- C++ -*-===// This file is distributed under the University of Illinois Open Source License. Se`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: PthreadHelperThreadProc, pthread_exit.
- Declared routine surface: ExitThread.
- Key types and data carriers: PthreadHelperCreateThreadInfo, pthread_t.
- Preprocessor fixtures: SANITIZER_PTHREAD_WRAPPERS_H, PTHREAD_CREATE, PTHREAD_JOIN.

## Control flow
Execution starts from PthreadHelperThreadProc, pthread_exit when the harness compiles, runs, or imports this file. Visible control constructs include 1 if, 2 for, 1 return. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "sanitizer_test_utils.h", <pthread.h>. Forward or external APIs referenced in this file: ExitThread. Library/runtime calls visible in the source: pthread_create, pthread_join. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/asan` or by matching declarations expected by generated companion sources.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 64 source lines, 2 function bodies.
