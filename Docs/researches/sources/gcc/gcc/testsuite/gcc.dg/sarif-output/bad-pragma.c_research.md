# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-pragma.c

## Purpose
This file is a GCC testsuite C testcase for `bad-pragma.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Verify that SARIF output can capture URLs in diagnostics related to a bad pragma.. It drives a diagnostic scenario whose output is consumed as SARIF, so source spelling, include chains, and caret locations must remain stable enough for structured report validation. Scenario-shaping options include -fdiagnostics-format=sarif-file -Wpragmas.

## Important APIs/data structures
- File-scope objects and declaration anchors: nonempty.
- Pragmas or target directives exercised directly: #pragma GCC diagnostic ignored "-Wmisleading-indenttion".

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler-pass dependencies are selected with options such as -fdiagnostics-format=sarif-file -Wpragmas. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fdiagnostics-format=sarif-file -Wpragmas. `dg-final` appears 2 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-pragma.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Pragma parsing and scope handling are central, so subtle diagnostic-stack or state-restoration changes can surface here first. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 16 source lines, 526 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), pragma coverage.
