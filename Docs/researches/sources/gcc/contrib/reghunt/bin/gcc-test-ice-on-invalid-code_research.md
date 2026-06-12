# Research: sources/gcc/contrib/reghunt/bin/gcc-test-ice-on-invalid-code

## Purpose
Implements a `reghunt` predicate for invalid source that should fail normally, with the bug being an internal compiler error instead.

## Important APIs/Data Structures
Uses the standard compiler/testcase environment and classifies output by grepping for `internal compiler error` versus generic `error`.

## Control Flow
It compiles the testcase, treats successful compilation or missing input as unexpected errors, returns `REG_FAIL` if an ICE string appears, and returns `REG_PASS` if compilation fails with an ordinary error diagnostic.

## Dependencies
Requires the configured compiler/testcase and shell text-processing tools.

## Integration Points
This is a reusable `REG_TEST` script for hunts targeting ICEs triggered by invalid programs.

## Risks
Diagnosis is string-based and assumes GCC's ICE wording remains recognizable. Mixed diagnostics could make interpretation ambiguous.

## Test/Build Signals
The per-ID compiler log and pass/fail/error exit status are the contract with the outer search script.
