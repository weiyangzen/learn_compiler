# Research: sources/gcc/contrib/reghunt/bin/gcc-test-segfault-on-valid-code

## Purpose
Implements a `reghunt` predicate for valid code that causes the compiler to segfault instead of compiling cleanly.

## Important APIs/Data Structures
Uses the normal `reghunt` compiler/testcase environment and scans the compiler log for `egmentation fault`.

## Control Flow
Successful compilation returns `REG_PASS`; missing input is an unexpected error; a log containing a segfault message returns `REG_FAIL`; any other failure mode returns `REG_ERROR`.

## Dependencies
Requires the configured compiler and testcase.

## Integration Points
Used when the target regression manifests specifically as a compiler crash rather than a generic ICE string.

## Risks
Crash detection relies on host/runtime messaging rather than structured crash status, so portability is limited.

## Test/Build Signals
The generated log and exit code provide the search predicate output.
