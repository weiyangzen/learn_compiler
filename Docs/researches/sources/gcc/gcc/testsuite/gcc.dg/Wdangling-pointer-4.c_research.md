# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdangling-pointer-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdangling-pointer` diagnostic behavior using the source pattern encoded in `Wdangling-pointer-4.c`. PR middle-end/104761 - bogus -Wdangling-pointer with cleanup and infinite loop The harness fixes compiler mode with `-O -Wall`.

## Important APIs/Data Structures
Typedefs: `i`. Primary declared or defined functions: `f`, `g`, `nowarn`. Key source forms: attribute annotations, aggregate types.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O -Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdangling-pointer` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O -Wall. Expected diagnostic counts: `bogus=1`. Representative expected text: `-Wdangling-pointer`.
