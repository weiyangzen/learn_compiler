# Research: sources/gcc/gcc/testsuite/gcc.dg/Wformat-overflow1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wformat-overflow1` diagnostic behavior using the source pattern encoded in `Wformat-overflow1.c`. The harness fixes compiler mode with `-Wformat-overflow -std=c23`.

## Important APIs/Data Structures
Primary declared or defined functions: `sprintf`, `test_warn`, `test_no_warn`. Key source forms: variadic declarations or macros, array indexing or declarators.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wformat-overflow -std=c23`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wformat-overflow1` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wformat-overflow -std=c23. Expected diagnostic counts: `warning=2`. Representative expected text: `-Wformat-overflow`; `-Wformat-overflow`.
