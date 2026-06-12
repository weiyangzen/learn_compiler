# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-7.c`. PR middle-end/101216 - spurious notes for function calls The harness fixes compiler mode with `-O2 -w`.

## Important APIs/Data Structures
Primary declared or defined functions: `getcwd`, `f`. Key source forms: attribute annotations, array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -w`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -w. Expected diagnostic counts: `bogus=1`.
