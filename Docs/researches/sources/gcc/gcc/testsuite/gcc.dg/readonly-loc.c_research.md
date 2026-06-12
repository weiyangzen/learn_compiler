# Research: sources/gcc/gcc/testsuite/gcc.dg/readonly-loc.c

## Purpose
This file is a GCC testsuite C testcase for `readonly-loc.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on func. Scenario-shaping options include -O.

## Important APIs/data structures
- Functions declared or defined here: func.

## Control flow
Execution and compiler pressure flow through func. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler-pass dependencies are selected with options such as -O. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O. `dg-error` contributes assignment of read-only location" "*(arr), assignment of read-only location" "*(arr + 4u), assignment of read-only location" "arr2\[0\], assignment of read-only location" "arr2\[1\]. The path `sources/gcc/gcc/testsuite/gcc.dg/readonly-loc.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 11 source lines, 425 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 `dg-error` marker(s).
