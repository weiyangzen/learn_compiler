# Research: sources/gcc/gcc/testsuite/gcc.dg/pure-3.c

## Purpose
This file is a GCC testsuite C testcase for `pure-3.c`. It is exercised through DejaGnu as a `compile { target nonpic` testcase and keeps its expected behavior close to the source via directives or assertions. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. Scenario-shaping options include -O2 -Wsuggest-attribute=pure.

## Important APIs/data structures
- File-scope objects and declaration anchors: global.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Visible statement structure includes 2 `for`, 2 `return`.

## Dependencies
Compiler-pass dependencies are selected with options such as -O2 -Wsuggest-attribute=pure. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile { target nonpic. `dg-options` contributes -O2 -Wsuggest-attribute=pure. `dg-warning` contributes candidate for attribute .pure.. `dg-bogus` contributes candidate. The path `sources/gcc/gcc/testsuite/gcc.dg/pure-3.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 24 source lines, 554 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-warning` marker(s), 2 `dg-bogus` marker(s).
