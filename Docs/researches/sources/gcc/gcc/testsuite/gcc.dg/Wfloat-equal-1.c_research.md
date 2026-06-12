# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfloat-equal-1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfloat-equal` diagnostic behavior using the source pattern encoded in `Wfloat-equal-1.c`. PR c/19999 The harness fixes compiler mode with `-Wfloat-equal`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `g`, `h`, `i`. Key source forms: complex-number types.

## Control Flow
Control flow is carried by 4 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wfloat-equal`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfloat-equal` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wfloat-equal. Expected diagnostic counts: `warning=4`. Representative expected text: `comparing floating-point`; `comparing floating-point`; `comparing floating-point`.
