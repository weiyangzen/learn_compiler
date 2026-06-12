# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch.c`. PR c/83656 - missing -Wbuiltin-declaration-mismatch on declaration without prototype The harness fixes compiler mode with `-std=gnu17 -Wall`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `abort`, `memcpy`, `memset`, `strlen`, `exit`, `printf`, `sprintf`. Key source forms: memory built-in call patterns.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -Wall. Expected diagnostic counts: `warning=3`. Representative expected text: `\\\[-Wbuiltin-declaration-mismatch]`; `\\\[-Wbuiltin-declaration-mismatch]`; `\\\[-Wbuiltin-declaration-mismatch]`.
