# Research: sources/gcc/gcc/testsuite/gcc.dg/Wenum-int-mismatch-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wenum-int-mismatch` diagnostic behavior using the source pattern encoded in `Wenum-int-mismatch-3.c`. PR c/105131 The harness fixes compiler mode with `-Wc++-compat -fno-short-enums`.

## Important APIs/Data Structures
Named data structures/types: `E`, `F`. Primary declared or defined functions: `foo`, `bar`, `foo2`, `bar2`, `fn1`, `fn2`. Key source forms: attribute annotations, enumeration types, array indexing or declarators.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wc++-compat -fno-short-enums`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wenum-int-mismatch` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wc++-compat -fno-short-enums. Expected diagnostic counts: `message=12`, `warning=12`. Representative expected text: `previous declaration`; `conflicting types`; `previous declaration`.
