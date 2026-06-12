# Research: sources/gcc/gcc/testsuite/gcc.dg/raw-string-1.c

## Purpose
This file is a GCC testsuite C testcase for `raw-string-1.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: PR c++/110343. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on main. Scenario-shaping options include -std=gnu23.

## Important APIs/data structures
- Functions declared or defined here: main.

## Control flow
Execution and compiler pressure flow through main. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler-pass dependencies are selected with options such as -std=gnu23. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu23. `dg-error` contributes raw string delimiter longer" "longer" { target *-*-*, stray" "stray" { target *-*-*, invalid character" "invalid" { target *-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/raw-string-1.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 25 source lines, 1046 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 10 `dg-error` marker(s).
