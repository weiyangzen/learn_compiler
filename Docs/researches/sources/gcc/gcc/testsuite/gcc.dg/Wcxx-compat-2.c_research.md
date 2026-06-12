# Research: sources/gcc/gcc/testsuite/gcc.dg/Wcxx-compat-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wcxx-compat` diagnostic behavior using the source pattern encoded in `Wcxx-compat-2.c`. The harness fixes compiler mode with `-std=gnu17 -Wc++-compat`.

## Important APIs/Data Structures
Key source forms: boolean scalar types.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -Wc++-compat`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wcxx-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-options`: -std=gnu17 -Wc++-compat. Expected diagnostic counts: `warning=34`. Representative expected text: `5:keyword`; `5:keyword`; `5:keyword`.
