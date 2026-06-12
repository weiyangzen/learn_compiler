# Research: sources/gcc/gcc/testsuite/gcc.dg/Wc99-c11-compat-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wc99-c11-compat` diagnostic behavior using the source pattern encoded in `Wc99-c11-compat-3.c`. The harness fixes compiler mode with `-std=gnu11 -pedantic-errors -Wc99-c11-compat`.

## Important APIs/Data Structures
Typedefs: `A`. Named data structures/types: `S`, `e`. Primary declared or defined functions: `foo`, `_Static_assert`, `fn`, `_Generic`. Key source forms: enumeration types, aggregate types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu11 -pedantic-errors -Wc99-c11-compat`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wc99-c11-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu11 -pedantic-errors -Wc99-c11-compat. Expected diagnostic counts: `warning=9`. Representative expected text: `ISO C99 doesn.t support unnamed structs/unions`; `ISO C99 does not support ._Noreturn.`; `redefinition of typedef .A.`.
