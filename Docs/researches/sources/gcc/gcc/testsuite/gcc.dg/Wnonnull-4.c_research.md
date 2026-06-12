# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-4.c`. PR middle-end/97188 - ICE passing a null VLA to a function expecting at least one element The harness fixes compiler mode with `-O -Wall -ftrack-macro-expansion=0`.

## Important APIs/Data Structures
Macros: `INT_MAX`, `INT_MIN`, `T`. Primary declared or defined functions: `test_fca_n`, `fca_n`, `T`, `test_fsa_x_n`, `fsa_x_n`, `test_fia_1_n`, `fia_1_n`, `test_fla_3_n`, `fla_3_n`, `test_fda_n_5`, `fda_n_5`, `test_fca_n_n`. Key source forms: array indexing or declarators.

## Control Flow
Control flow is carried by 6 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O -Wall -ftrack-macro-expansion=0`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O -Wall -ftrack-macro-expansion=0. Expected diagnostic counts: `bogus=18`, `message=6`, `warning=19`. Representative expected text: `in a call to function 'fca_n'`; `bound argument 1 value -\\d+ is negative for a variable length array argument 2 of type 'char\\\[n]'`; `bound argument 1 value \\\[-\\d+, -1] is negative for a variable length array argument 2 of type 'char\\\[n]`.
