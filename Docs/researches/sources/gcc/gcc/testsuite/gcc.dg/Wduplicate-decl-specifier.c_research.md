# Research: sources/gcc/gcc/testsuite/gcc.dg/Wduplicate-decl-specifier.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wduplicate-decl-specifier` diagnostic behavior using the source pattern encoded in `Wduplicate-decl-specifier.c`. PR43651 The harness fixes compiler mode with `-Wduplicate-decl-specifier`.

## Important APIs/Data Structures
Macros: `CT2`, `VT2`, `RT2`. Typedefs: `CT1`, `VT1`, `RT1`, `CCT1`, `CCT2`, `CT1C`, `CT2C`, `CIC`. Primary declared or defined functions: `foo`, `c1`, `c2`, `c3`, `c4`, `c5`, `v1`, `v2`, `v3`, `v4`, `v5`, `r1`.

## Control Flow
Control flow is carried by 15 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wduplicate-decl-specifier`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wduplicate-decl-specifier` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wduplicate-decl-specifier. Expected diagnostic counts: `warning=9`. Representative expected text: `duplicate .const.`; `duplicate .volatile.`; `duplicate .restrict.`.
