# Research: sources/gcc/gcc/testsuite/g++.dg/asan/asan_globals_test-wrapper.cc

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `asan_globals_test-wrapper` testcase family and is exercised as a support-unit coverage unit rather than as production library code.

## Important APIs/data structures
- Preprocessor fixtures: DEJAGNU_GTEST_H.

## Control flow
The testcase is mostly expression-driven and relies on top-level declarations or initializers rather than deep runtime control flow. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: "asan_globals_test.cc". The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
The test contract is encoded inline in `asan_globals_test-wrapper.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 2 source lines.
