# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattributes-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wattributes` diagnostic behavior using the source pattern encoded in `Wattributes-7.c`. PR c/81566 - invalid attribute aligned accepted on functions The harness fixes compiler mode with `-Wall -Wattributes -ftrack-macro-expansion=0`.

## Important APIs/Data Structures
Macros: `ATTR`, `ALIGN`. Primary declared or defined functions: `ALIGN`, `falign32_2`, `falign64_3`, `falign64_4`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 3 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wattributes -ftrack-macro-expansion=0`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wattributes` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wattributes -ftrack-macro-expansion=0. Expected diagnostic counts: `message=2`, `warning=7`. Representative expected text: `ignoring attribute .aligned \\(16\\). because it conflicts with attribute .aligned \\(32\\).`; `previous declaration here`; `ignoring attribute .aligned \\(16\\). because it conflicts with attribute .aligned \\(32\\).`.
