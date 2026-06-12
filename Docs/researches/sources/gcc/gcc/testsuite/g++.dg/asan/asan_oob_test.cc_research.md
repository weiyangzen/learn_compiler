# Research: sources/gcc/gcc/testsuite/g++.dg/asan/asan_oob_test.cc

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `asan_oob_test` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `===-- asan_oob_test.cc --------------------------------------------------===// This file is distributed under the University of Illinois Open Source License. Se`.

## Important APIs/data structures
- Defined routines: asan_write_sized_aligned, oob_test, OOBTest.
- Declared routine surface: asan_write, free_aaa, sprintf, asan_write_sized_aligned, free.
- GTest entry points: AddressSanitizer.OOB_char, AddressSanitizer.OOB_int, AddressSanitizer.OOBRightTest, AddressSanitizer.LargeOOBRightTest, AddressSanitizer.DISABLED_DemoOOBLeftLow, AddressSanitizer.DISABLED_DemoOOBLeftHigh, and 2 more.

## Control flow
Execution starts from asan_write_sized_aligned, oob_test, OOBTest when the harness compiles, runs, or imports this file. Visible control constructs include 1 catch, 7 if, 9 for. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "asan_test_utils.h". Forward or external APIs referenced in this file: asan_write, free_aaa, sprintf, asan_write_sized_aligned, free. Library/runtime calls visible in the source: fprintf, free, malloc. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
The test contract is encoded inline in `asan_oob_test.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 128 source lines, 8 gtest registrations, 3 function bodies.
