# Research: sources/gcc/gcc/testsuite/gcc.dg/Wno-attribute-warning.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wno-attribute-warning` diagnostic behavior using the source pattern encoded in `Wno-attribute-warning.c`. The harness fixes compiler mode with `-Werror -Wno-error=attribute-warning`.

## Important APIs/Data Structures
Primary declared or defined functions: `f1`, `func1`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Werror -Wno-error=attribute-warning`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wno-attribute-warning` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Werror -Wno-error=attribute-warning. Expected diagnostic counts: `warning=1`. Representative expected text: `'f1' declared with attribute warning: Please avoid f1`.
