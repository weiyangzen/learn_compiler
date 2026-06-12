# Research: sources/gcc/gcc/testsuite/gcc.dg/Wcxx-compat-10.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wcxx-compat` diagnostic behavior using the source pattern encoded in `Wcxx-compat-10.c`. The harness fixes compiler mode with `-Wc++-compat`.

## Important APIs/Data Structures
Typedefs: `s2`, `s1`, `s3`, `s4`, `s5`, `s6`, `s7`, `s8`. Named data structures/types: `s1`, `s2`, `s3`, `s4`, `s5`, `s6`, `e1`, `e2`, `e3`, `e5`, `e6`, `e7`. Primary declared or defined functions: `f1`, `f2`, `f3`, `f4`. Key source forms: enumeration types, aggregate types.

## Control Flow
Control flow is carried by 4 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wc++-compat`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wcxx-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wc++-compat. Expected diagnostic counts: `message=8`, `warning=8`. Representative expected text: `note: originally defined here`; `invalid in C\[+\]\[+\]`; `note: originally defined here`.
