# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnested-externs-1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnested-externs` diagnostic behavior using the source pattern encoded in `Wnested-externs-1.c`. Test -Wnested-externs. Origin: Joseph Myers <joseph@codesourcery.com> The harness fixes compiler mode with `-Wnested-externs`.

## Important APIs/Data Structures
Primary declared or defined functions: `f0`, `f1`, `g`, `f2`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wnested-externs`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnested-externs` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wnested-externs. Expected diagnostic counts: `warning=7`. Representative expected text: `nested extern declaration of 'a'`; `nested extern declaration of 'b'`; `nested extern declaration of 'c'`.
