# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/multiple-outputs.c

## Purpose
This file is a GCC testsuite C testcase for `multiple-outputs.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Verify that we can output multiple different versions of SARIF with -fdiagnostics-add-output (specifying version and filename), as well as usual text output., Verify that SARIF output can capture secondary locations relating to a diagnostic.. It drives a diagnostic scenario whose output is consumed as SARIF, so source spelling, include chains, and caret locations must remain stable enough for structured report validation. The visible callable surface centers on missing_semicolon. Scenario-shaping options include -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.1.sarif,version=2.1, -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.2.sarif,version=2.2-prerelease.

## Important APIs/data structures
- Functions declared or defined here: missing_semicolon.

## Control flow
Execution and compiler pressure flow through missing_semicolon. Visible statement structure includes 1 `return`.

## Dependencies
Compiler-pass dependencies are selected with options such as -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.1.sarif,version=2.1, -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.2.sarif,version=2.2-prerelease. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-additional-options` contributes -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.1.sarif,version=2.1, -fdiagnostics-add-output=sarif:file=multiple-outputs-c.2.2.sarif,version=2.2-prerelease. `dg-error` contributes expected ';' before '.' token. `dg-final` appears 4 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/multiple-outputs.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 27 source lines, 1134 bytes, 1 `dg-do` marker(s), 2 `dg-additional-options` marker(s), 1 `dg-error` marker(s), 4 `dg-final` marker(s).
