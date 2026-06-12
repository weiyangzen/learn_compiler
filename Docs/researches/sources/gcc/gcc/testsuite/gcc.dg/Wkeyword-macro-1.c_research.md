# Research: sources/gcc/gcc/testsuite/gcc.dg/Wkeyword-macro-1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wkeyword-macro` diagnostic behavior using the source pattern encoded in `Wkeyword-macro-1.c`. The harness fixes compiler mode with `-Wkeyword-macro -std=c23`.

## Important APIs/Data Structures
Macros: `_Alignas`, `_Alignof`, `_Atomic`, `_BitInt`, `_Bool`, `_Complex`, `_Decimal128`, `_Decimal32`. Key source forms: complex-number types, boolean scalar types, enumeration types, aggregate types, branching constructs that affect definite initialization or fallthrough analysis.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wkeyword-macro -std=c23`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wkeyword-macro` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: preprocess. `dg-options`: -Wkeyword-macro -std=c23. Expected diagnostic counts: `warning=59`. Representative expected text: `keyword '_Alignas' defined as macro`; `keyword '_Alignof' defined as macro`; `keyword '_Atomic' defined as macro`.
