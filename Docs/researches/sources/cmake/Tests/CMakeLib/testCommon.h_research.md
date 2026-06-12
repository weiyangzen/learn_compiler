# Research: sources/cmake/Tests/CMakeLib/testCommon.h

## Purpose
Provides the lightweight assertion and test-runner utilities shared by many `CMakeLib` unit tests.

## Important APIs/Data Structures
- Macros `ASSERT_TRUE`, `ASSERT_EQUAL`, and `BOOL_STRING`.
- Inline helper `runTests(std::initializer_list<std::function<bool()>>, bool fail_fast = true)`.

## Control Flow
- Assertion macros print a failure message with source line information and return `false` from the current test function.
- `runTests()` executes each provided boolean test in order, optionally stopping on the first failure, and prints `Passed` when all checks succeed.

## Dependencies
- Exports `<functional>`, `<initializer_list>`, and `<iostream>` for consumers.

## Integration Points
- Central harness dependency for most non-Qt `CMakeLib` tests in the listed set.
- The macros shape how failures are reported across those tests, which is why `testAssert.cxx` verifies them explicitly.

## Risks
- Macro-based early returns assume the surrounding function returns `bool`; misuse in other return types would be unsafe.
- `ASSERT_EQUAL` relies on stream insertion for readable diagnostics, which may be poor for complex types.

## Test/Build Signals
- Shared infrastructure header rather than a standalone test.
- `runTests()` default `fail_fast` behavior explains why many test entry points stop at the first failing section.
