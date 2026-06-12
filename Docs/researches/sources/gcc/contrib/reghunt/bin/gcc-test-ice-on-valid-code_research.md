# Research: sources/gcc/contrib/reghunt/bin/gcc-test-ice-on-valid-code

## Purpose
Implements a `reghunt` predicate for valid source that should compile successfully, with the bug being an internal compiler error instead.

## Important APIs/Data Structures
Uses `REG_TEST_COMPILER`, `REG_OPTS`, `REG_TESTCASE`, and the standard `REG_PASS`/`REG_FAIL`/`REG_ERROR` codes. It looks for `nternal.* error` in compiler output.

## Control Flow
The script compiles the testcase. Success returns `REG_PASS`; missing input returns `REG_ERROR`; a diagnostic matching the ICE regex returns `REG_FAIL`; any other nonzero result is treated as an unexpected error.

## Dependencies
Requires a working compiler build and testcase.

## Integration Points
Used in hunts for revisions that introduced or fixed ICEs on valid code.

## Risks
The regex is loose enough to catch varied ICE wording but still depends on text diagnostics rather than structured status. Non-ICE compiler failures on valid code are treated as infrastructure errors, not as searchable outcomes.

## Test/Build Signals
The `.out` file and exit code are the only integration signals.
