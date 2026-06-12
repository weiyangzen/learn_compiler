# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdeclaration-after-statement-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdeclaration-after-statement` diagnostic behavior using the source pattern encoded in `Wdeclaration-after-statement-4.c`. The harness fixes compiler mode with `-std=c90 -pedantic -Wno-declaration-after-statement`.

## Important APIs/Data Structures
Named data structures/types: `foo`. Primary declared or defined functions: `abort`, `exit`, `main`. Key source forms: aggregate types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c90 -pedantic -Wno-declaration-after-statement`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdeclaration-after-statement` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c90 -pedantic -Wno-declaration-after-statement. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
