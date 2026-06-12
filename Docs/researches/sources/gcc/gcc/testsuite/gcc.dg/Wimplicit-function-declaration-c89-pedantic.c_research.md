# Research: sources/gcc/gcc/testsuite/gcc.dg/Wimplicit-function-declaration-c89-pedantic.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wimplicit-function-declaration-c89-pedantic` diagnostic behavior using the source pattern encoded in `Wimplicit-function-declaration-c89-pedantic.c`. The harness fixes compiler mode with `-std=c89 -pedantic-errors -Wimplicit-function-declaration`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `puts`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c89 -pedantic-errors -Wimplicit-function-declaration`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wimplicit-function-declaration-c89-pedantic` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c89 -pedantic-errors -Wimplicit-function-declaration. Expected diagnostic counts: `warning=1`. Representative expected text: `implicit declaration of function`.
