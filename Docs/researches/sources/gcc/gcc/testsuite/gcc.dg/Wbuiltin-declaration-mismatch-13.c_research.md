# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-13.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-13.c`. PR middle-end/93926 - ICE on a built-in redeclaration returning an integer instead of a pointer The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `ret_calloc`, `calloc`, `ret_malloc`, `malloc`, `ret_realloc`, `realloc`, `ret_strdup`, `strdup`, `ret_strndup`, `strndup`, `ret_strcmp`, `strcmp`.

## Control Flow
Control flow is carried by 9 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `warning=9`. Representative expected text: `\\\[-Wbuiltin-declaration-mismatch`; `\\\[-Wbuiltin-declaration-mismatch`; `\\\[-Wbuiltin-declaration-mismatch`.
