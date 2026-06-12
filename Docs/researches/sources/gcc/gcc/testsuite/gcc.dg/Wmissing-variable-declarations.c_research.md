# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmissing-variable-declarations.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmissing-variable-declarations` diagnostic behavior using the source pattern encoded in `Wmissing-variable-declarations.c`. The harness fixes compiler mode with `-Wmissing-variable-declarations`.

## Important APIs/Data Structures
Named data structures/types: `g4`. Primary declared or defined functions: `g2`, `g6`. Key source forms: aggregate types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wmissing-variable-declarations`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmissing-variable-declarations` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wmissing-variable-declarations. Expected diagnostic counts: `warning=5`. Representative expected text: `no previous declaration for 'b0'`; `no previous declaration for 'b1'`; `no previous declaration for 'b2'`.
