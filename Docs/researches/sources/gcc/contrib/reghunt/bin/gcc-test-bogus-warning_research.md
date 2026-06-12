# Research: sources/gcc/contrib/reghunt/bin/gcc-test-bogus-warning

## Purpose
Implements a `reghunt` predicate for bugs where valid code compiles but should not trigger a warning.

## Important APIs/Data Structures
Uses the standard `reghunt` environment variables for compiler, options, testcase, bug ID, and pass/fail/error exit codes. Compiler output is captured in a per-ID log file.

## Control Flow
It compiles the testcase, treats compile failure as unexpected error, greps for `warning`, and returns `REG_FAIL` when a warning is present or `REG_PASS` when no warning appears.

## Dependencies
Requires the configured compiler/testcase and basic shell utilities.

## Integration Points
Serves as a drop-in `REG_TEST` implementation for warning-regression hunts.

## Risks
The warning check is broad substring matching, so unrelated warnings or wording changes can skew results. It also assumes compilation success is required for all meaningful outcomes.

## Test/Build Signals
The `.out` compiler log plus exit code provide the signal consumed by the search driver.
