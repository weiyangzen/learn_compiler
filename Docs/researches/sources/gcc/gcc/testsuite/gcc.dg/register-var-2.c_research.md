# Research: sources/gcc/gcc/testsuite/gcc.dg/register-var-2.c

## Purpose
This file is a GCC testsuite C testcase for `register-var-2.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: PR/18160, This should yield an error even without -pedantic.. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on g, f. Scenario-shaping options include -ansi.

## Important APIs/data structures
- Functions declared or defined here: g, f.

## Control flow
Execution and compiler pressure flow through g, f. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler-pass dependencies are selected with options such as -ansi. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -ansi. `dg-error` contributes address of register variable. The path `sources/gcc/gcc/testsuite/gcc.dg/register-var-2.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 14 source lines, 242 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s).
