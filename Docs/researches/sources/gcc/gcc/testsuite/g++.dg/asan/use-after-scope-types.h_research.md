# Research: sources/gcc/gcc/testsuite/g++.dg/asan/use-after-scope-types.h

## Purpose
This file contributes GCC testsuite coverage for AddressSanitizer runtime and harness behavior. It belongs to the `use-after-scope-types` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: Store, Access, test.
- Key types and data carriers: Ptr, T.
- Attributes or standard attributes exercised: noinline.

## Control flow
Execution starts from Store, Access, test when the harness compiles, runs, or imports this file. ASan harness files usually alternate between setup helpers, a faulting action, and a death-or-survival assertion, so the essential flow is orchestrated around runtime interception points rather than business logic.

## Dependencies
Direct includes: <stdlib.h>, <string>, <vector>. The file also depends on the local sanitizer/gtest-style support headers in the same testsuite subtree for assertions, portability shims, and helper macros.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/asan` or by matching declarations expected by generated companion sources.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 30 source lines, 3 function bodies.
