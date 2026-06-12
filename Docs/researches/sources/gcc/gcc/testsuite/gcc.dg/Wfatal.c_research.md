# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfatal.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfatal` diagnostic behavior using the source pattern encoded in `Wfatal.c`. The harness fixes compiler mode with `-Woverflow -Werror=div-by-zero -Wfatal-errors`.

## Important APIs/Data Structures
Headers: `limits.h`.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Woverflow -Werror=div-by-zero -Wfatal-errors`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfatal` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Woverflow -Werror=div-by-zero -Wfatal-errors. Expected diagnostic counts: `error=1`, `message=2`, `warning=1`. Representative expected text: `integer overflow in expression`; `division by zero`; `some warnings being treated as errors`.
