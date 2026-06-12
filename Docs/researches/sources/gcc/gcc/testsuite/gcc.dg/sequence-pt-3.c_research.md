# Research: sources/gcc/gcc/testsuite/gcc.dg/sequence-pt-3.c

## Purpose
This file is a GCC testsuite C testcase for `sequence-pt-3.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: More sequence point warning tests. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on bar, foo. Scenario-shaping options include -Wsequence-point.

## Important APIs/data structures
- Functions declared or defined here: bar, foo.

## Control flow
Execution and compiler pressure flow through bar, foo. Visible statement structure includes 1 `return`.

## Dependencies
Compiler-pass dependencies are selected with options such as -Wsequence-point. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -Wsequence-point. `dg-warning` contributes undefined" "sequence point warning. The path `sources/gcc/gcc/testsuite/gcc.dg/sequence-pt-3.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 15 source lines, 328 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-warning` marker(s).
