# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdeclaration-after-statement-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdeclaration-after-statement` diagnostic behavior using the source pattern encoded in `Wdeclaration-after-statement-2.c`. Test for C99 mixed declarations and code giving warnings, not error with -Wdeclaration-after-statement.  See also c9?-mixdecl-*. Origin: Joseph Myers <jsm28@cam.ac.uk> The harness fixes compiler mode with `-std=c99 -pedantic-errors -Wdeclaration-after-statement`.

## Important APIs/Data Structures
Named data structures/types: `foo`. Primary declared or defined functions: `abort`, `exit`, `main`. Key source forms: aggregate types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c99 -pedantic-errors -Wdeclaration-after-statement`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdeclaration-after-statement` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: run. `dg-options`: -std=c99 -pedantic-errors -Wdeclaration-after-statement. Expected diagnostic counts: `warning=2`.
