# Research: sources/gcc/gcc/testsuite/gcc.dg/Wduplicate-decl-specifier-c11.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wduplicate-decl-specifier-c11` diagnostic behavior using the source pattern encoded in `Wduplicate-decl-specifier-c11.c`. The harness fixes compiler mode with `-std=c11 -Wduplicate-decl-specifier`.

## Important APIs/Data Structures
Macros: `AT2`. Typedefs: `AT1`, `AAT1`, `AAT2`, `AT1A`, `AT2A`, `AIA`. Primary declared or defined functions: `foo`, `a1`, `a2`, `a3`, `a4`, `a5`.

## Control Flow
Control flow is carried by 6 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c11 -Wduplicate-decl-specifier`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wduplicate-decl-specifier-c11` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c11 -Wduplicate-decl-specifier. Expected diagnostic counts: `warning=3`. Representative expected text: `duplicate ._Atomic.`; `duplicate ._Atomic.`; `duplicate ._Atomic.`.
