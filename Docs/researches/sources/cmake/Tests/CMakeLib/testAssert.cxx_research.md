# Research: sources/cmake/Tests/CMakeLib/testAssert.cxx

## Purpose
Self-tests the lightweight assertion macros from `testCommon.h`, especially `ASSERT_EQUAL` success and failure formatting.

## Important APIs/Data Structures
- `ASSERT_EQUAL` and `runTests()` from `testCommon.h`.
- `WrapFailureInBlockFixture` to bracket expected failure output in the log.
- Lambdas `fail_int` and `fail_string` used to intentionally trigger assertion failures.

## Control Flow
- `testASSERT_EQUAL()` verifies the macro succeeds on boolean and string comparisons.
- `testASSERT_EQUALFail()` prints begin/end markers, triggers integer and string assertion failures, and inverts the combined result so the overall test still passes when the failures are correctly detected.
- `testAssert()` runs both checks via `runTests`.

## Dependencies
- Depends on `testCommon.h` and `<string>`.

## Integration Points
- Validates the local test harness macros used across many `CMakeLib` unit tests.
- Expected-failure bracketing helps log parsers and humans distinguish intentional assertion output from real regressions.

## Risks
- If assertion macros change output formatting, this test may still pass because it checks boolean behavior rather than exact text.
- The intentional failure path can look alarming in logs unless the markers are preserved.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Covers both success and expected-failure paths of the assertion helper layer.
