# Research: sources/gcc/gcc/testsuite/g++.dg/asan/asan_str_test.cc

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `asan_str_test` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `=-- asan_str_test.cc ----------------------------------------------------===// This file is distributed under the University of Illinois Open Source License. Se`.

## Important APIs/data structures
- Defined routines: StrLenOOBTestTemplate, RunStrChrTest, RunStrCmpTest, RunStrNCmpTest, OverlapErrorMessage, CallAtoi, and 6 more.
- Declared routine surface: break_optimization, StrLenOOBTestTemplate, free, memcpy, Ident, strcpy, and 13 more.
- GTest entry points: AddressSanitizer.StrLenOOBTest, AddressSanitizer.WcsLenTest, AddressSanitizer.StrNLenOOBTest, AddressSanitizer.StrDupOOBTest, AddressSanitizer.StrCpyOOBTest, AddressSanitizer.StrNCpyOOBTest, and 12 more.
- Key types and data carriers: fill, NULL.

## Control flow
Execution starts from StrLenOOBTestTemplate, RunStrChrTest, RunStrCmpTest, RunStrNCmpTest, OverlapErrorMessage, CallAtoi, and 6 more when the harness compiles, runs, or imports this file. Visible control constructs include 16 if, 6 for, 1 return. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "asan_test_utils.h", <AvailabilityMacros.h>. Forward or external APIs referenced in this file: break_optimization, StrLenOOBTestTemplate, free, memcpy, Ident, strcpy, and 13 more. Library/runtime calls visible in the source: free, malloc, memcpy, memmove, memset, strcat, and 3 more. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
The test contract is encoded inline in `asan_str_test.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 599 source lines, 18 gtest registrations, 12 function bodies.
