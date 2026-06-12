# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-6.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-6.c`. Verify that attribute nonnull on global and local function declarations or those to pointers to functions is merged. The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Primary declared or defined functions: `fnonnull_local_local`, `fnonnull1`, `gnonnull_local_local`, `fnonnull_local_global`, `fnonnull2`, `gnonnull_local_global`, `fnonnull_global_local`, `fnonnull3`, `gnonnull_global_local`, `pfnonnull_local_local`, `pfnonnull1`, `gpnonnull_local_local`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 12 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. The file contains `xfail` metadata, indicating a known fragility or an expected temporary mismatch on some targets/configurations.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `warning=12`. Representative expected text: `\\\[-Wnonnull`; `\\\[-Wnonnull`; `\\\[-Wnonnull`.
