# Research: sources/gcc/gcc/testsuite/gcc.dg/Wkeyword-macro-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wkeyword-macro` diagnostic behavior using the source pattern encoded in `Wkeyword-macro-7.c`. The harness fixes compiler mode with `-Wkeyword-macro -std=c17`.

## Important APIs/Data Structures
Key source forms: complex-number types, boolean scalar types, branching constructs that affect definite initialization or fallthrough analysis.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wkeyword-macro -std=c17`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wkeyword-macro` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: preprocess. `dg-options`: -Wkeyword-macro -std=c17. Expected diagnostic counts: `warning=44`. Representative expected text: `undefining keyword '_Alignas'`; `undefining keyword '_Alignof'`; `undefining keyword '_Atomic'`.
