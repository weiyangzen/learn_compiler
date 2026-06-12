# Research: sources/gcc/gcc/testsuite/g++.dg/asan/sanitizer_test_utils.h

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `sanitizer_test_utils` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `===-- sanitizer_test_utils.h ----------------------------------*- C++ -*-===// This file is distributed under the University of Illinois Open Source License. Se`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: __attribute__, Ident, my_rand_r, my_rand.
- Declared routine surface: __volatile__, break_optimization, my_rand_r.
- Key types and data carriers: T.
- Preprocessor fixtures: SANITIZER_TEST_UTILS_H, INCLUDED_FROM_SANITIZER_TEST_UTILS_H, NOINLINE, UNUSED, USED, __has_feature, and 7 more.
- Attributes or standard attributes exercised: noinline, unused, used, no_sanitize_address.

## Control flow
Execution starts from __attribute__, Ident, my_rand_r, my_rand when the harness compiles, runs, or imports this file. Visible control constructs include 11 if, 1 for, 3 return. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: <windows.h>, "sanitizer_test_config.h", <stdint.h>. Forward or external APIs referenced in this file: __volatile__, break_optimization, my_rand_r. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/asan` or by matching declarations expected by generated companion sources.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 118 source lines, 4 function bodies.
