# Research: sources/gcc/gcc/testsuite/gcc.dg/Wchar-subscripts.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wchar-subscripts` diagnostic behavior using the source pattern encoded in `Wchar-subscripts.c`. Copyright (C) 2005  Free Software Foundation. by Gabriel Dos Reis  <gdr@integrable-solutions.net> The harness fixes compiler mode with `-Wchar-subscripts`.

## Important APIs/Data Structures
Primary declared or defined functions: `main`. Key source forms: array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wchar-subscripts`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wchar-subscripts` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wchar-subscripts. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
