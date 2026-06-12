# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/missing-semicolon.c

## Purpose
This file is a GCC testsuite C testcase for `missing-semicolon.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Verify that SARIF output can capture secondary locations relating to a diagnostic.. It drives a diagnostic scenario whose output is consumed as SARIF, so source spelling, include chains, and caret locations must remain stable enough for structured report validation. The visible callable surface centers on missing_semicolon. Scenario-shaping options include -fdiagnostics-format=sarif-file.

## Important APIs/data structures
- Functions declared or defined here: missing_semicolon.

## Control flow
Execution and compiler pressure flow through missing_semicolon. Visible statement structure includes 1 `return`.

## Dependencies
Compiler-pass dependencies are selected with options such as -fdiagnostics-format=sarif-file. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fdiagnostics-format=sarif-file. `dg-final` appears 2 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/missing-semicolon.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 22 source lines, 737 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s).
