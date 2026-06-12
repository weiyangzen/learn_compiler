# Research: sources/gcc/gcc/testsuite/g++.dg/asan/asan_test_utils.h

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `asan_test_utils` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `===-- asan_test_utils.h ---------------------------------------*- C++ -*-===// This file is distributed under the University of Illinois Open Source License. Se`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: asan_write.
- Declared routine surface: free_aaa, RightOOBErrorMessage, RightOOBWriteMessage, RightOOBReadMessage, LeftOOBErrorMessage, LeftOOBWriteMessage, and 4 more.
- Key types and data carriers: U1, U2, U4, U8.
- Preprocessor fixtures: ASAN_TEST_UTILS_H, INCLUDED_FROM_ASAN_TEST_UTILS_H, ASAN_THROW.

## Control flow
Execution starts from asan_write when the harness compiles, runs, or imports this file. Visible control constructs include 5 if, 1 for. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "asan_test_config.h", "sanitizer_test_utils.h", "sanitizer_pthread_wrappers.h", <stdio.h>, <signal.h>, <stdlib.h>, and 13 more. Forward or external APIs referenced in this file: free_aaa, RightOOBErrorMessage, RightOOBWriteMessage, RightOOBReadMessage, LeftOOBErrorMessage, LeftOOBWriteMessage, and 4 more. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/asan` or by matching declarations expected by generated companion sources.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 108 source lines, 1 function bodies.
