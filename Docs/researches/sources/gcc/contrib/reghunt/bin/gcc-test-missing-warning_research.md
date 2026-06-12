# Research: sources/gcc/contrib/reghunt/bin/gcc-test-missing-warning

## Purpose
Implements a `reghunt` predicate for bugs where the compiler should emit a warning on valid code but fails to do so.

## Important APIs/Data Structures
Relies on the common `reghunt` compiler/testcase environment and scans compiler output for the literal word `warning`.

## Control Flow
It compiles the testcase, treats compile failure as unexpected error, returns `REG_PASS` if a warning is found, and `REG_FAIL` if compilation succeeds silently.

## Dependencies
Requires the configured compiler and testcase plus shell utilities.

## Integration Points
This script complements `gcc-test-bogus-warning` and is used when the sought behavioral transition is warning appearance rather than warning disappearance.

## Risks
Simple substring matching can misclassify unrelated warnings, warning-option notes, or localized diagnostics.

## Test/Build Signals
The compiler output log and exit status are the full result interface.
