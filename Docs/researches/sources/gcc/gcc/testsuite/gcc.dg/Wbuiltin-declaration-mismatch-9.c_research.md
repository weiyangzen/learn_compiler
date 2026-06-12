# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-9.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-9.c`. PR c/88886 - ice in get_constant, at c-family/c-format.c:292 The harness fixes compiler mode with `-fpermissive -Wall`.

## Important APIs/Data Structures
Primary declared or defined functions: `sscanf`, `a`. Key source forms: variadic declarations or macros, array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-fpermissive -Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -fpermissive -Wall. Expected diagnostic counts: `warning=2`. Representative expected text: `conflicting types for built-in function .sscanf.; expected .int\\\(const char \\\*, const char \\\*, ...\\\).`; `passing argument 2 of .sscanf. from incompatible pointer type`.
