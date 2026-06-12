# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-8.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-8.c`. PR c/108986 The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Primary declared or defined functions: `foo`, `main`. Key source forms: array declarators with qualifiers or VLA forms.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `warning=1`. Representative expected text: `argument 1 null where non-null expected`.
