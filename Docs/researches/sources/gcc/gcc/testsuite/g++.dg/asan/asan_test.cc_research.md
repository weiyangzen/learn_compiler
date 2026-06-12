# Research: sources/gcc/gcc/testsuite/g++.dg/asan/asan_test.cc

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `asan_test` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `===-- asan_test.cc ------------------------------------------------------===// This file is distributed under the University of Illinois Open Source License. Se`.

## Important APIs/data structures
- Defined routines: free_ccc, free_bbb, free_aaa, uaf_test, TSDDestructor, my_sigaction_sighandler, and 33 more.
- Declared routine surface: free_aaa, fprintf, asan_write, free, memset, pthread_setspecific, and 35 more.
- GTest entry points: AddressSanitizer.HasFeatureAddressSanitizerTest, AddressSanitizer.SimpleDeathTest, AddressSanitizer.VariousMallocsTest, AddressSanitizer.CallocTest, AddressSanitizer.CallocReturnsZeroMem, AddressSanitizer.VallocTest, and 72 more.
- Key types and data carriers: Packed5, StructWithBitField, StructWithBitFields_8_24, LargeStruct.
- Preprocessor fixtures: READ_TEST.
- Attributes or standard attributes exercised: packed.

## Control flow
Execution starts from free_ccc, free_bbb, free_aaa, uaf_test, TSDDestructor, my_sigaction_sighandler, and 33 more when the harness compiles, runs, or imports this file. Visible control constructs include 2 try, 2 catch, 1 switch, 52 if, 34 for, 1 while, 38 return. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "asan_test_utils.h", <emmintrin.h>. Forward or external APIs referenced in this file: free_aaa, fprintf, asan_write, free, memset, pthread_setspecific, and 35 more. Compiler builtins referenced directly: __builtin_longjmp, __builtin_setjmp. Library/runtime calls visible in the source: abort, calloc, delete, exit, fprintf, free, and 9 more. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
The test contract is encoded inline in `asan_test.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 1286 source lines, 78 gtest registrations, 39 function bodies.
