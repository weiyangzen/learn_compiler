# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-14.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-14.c`. PR c/94040 - ICE on a call to an invalid redeclaration of strftime The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Typedefs: `size_t`. Named data structures/types: `tm`. Primary declared or defined functions: `strftime`, `call_strftime`, `strchr`, `strcmp`, `strncmp`, `strlen`, `strnlen`, `test_builtin_calls`, `test_nonbuiltin_calls`. Key source forms: aggregate types.

## Control Flow
Control flow is carried by 3 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `warning=8`. Representative expected text: `-Wbuiltin-declaration-mismatch`; `-Wbuiltin-declaration-mismatch`; `-Wbuiltin-declaration-mismatch`.
