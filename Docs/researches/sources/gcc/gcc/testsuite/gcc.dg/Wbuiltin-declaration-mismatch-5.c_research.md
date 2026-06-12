# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-5.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-5.c`. PR testsuite/88098 - FAIL: gcc.dg/Wbuiltin-declaration-mismatch-4.c The harness fixes compiler mode with `-std=gnu17 -Wbuiltin-declaration-mismatch -fshort-enums`.

## Important APIs/Data Structures
Named data structures/types: `E`. Primary declared or defined functions: `abs`, `fabs`, `test_short_enums`. Key source forms: enumeration types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -Wbuiltin-declaration-mismatch -fshort-enums`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -Wbuiltin-declaration-mismatch -fshort-enums. Expected diagnostic counts: `message=1`, `warning=1`. Representative expected text: `built-in .fabs. declared here`; `.fabs. argument 1 promotes to .int. where .double. is expected in a call to built-in function declared without prototype`.
