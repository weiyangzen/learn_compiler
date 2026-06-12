# Research: sources/gcc/contrib/reghunt/bin/gcc-test-rejects-valid

## Purpose
Implements a `reghunt` predicate for bugs where valid code is incorrectly rejected by the compiler.

## Important APIs/Data Structures
Uses the standard `reghunt` environment and looks for successful compilation versus an `error` message in the compiler log.

## Control Flow
The script compiles the testcase. Success yields `REG_PASS`; missing input or missing diagnostics produce `REG_ERROR`; ordinary compilation failure with an error diagnostic yields `REG_FAIL`.

## Dependencies
Requires the configured compiler/testcase and shell tools.

## Integration Points
Suitable as `REG_TEST` for searches locating when a valid testcase started or stopped being rejected.

## Risks
As with the other predicate scripts, the logic is tied to exit codes and broad greps, not precise parsing of diagnostics.

## Test/Build Signals
The per-ID log plus return code drive the outer binary search.
