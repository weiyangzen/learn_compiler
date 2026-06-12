# Research: sources/gcc/gcc/testsuite/gcc.dg/Wcxx-compat-14.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wcxx-compat` diagnostic behavior using the source pattern encoded in `Wcxx-compat-14.c`. The harness fixes compiler mode with `-Wc++-compat`.

## Important APIs/Data Structures
Key source forms: array indexing or declarators.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wc++-compat`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wcxx-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wc++-compat. Expected diagnostic counts: `warning=1`. Representative expected text: `initializer-string for array of 'char' is too long for C\\\+\\\+`.
