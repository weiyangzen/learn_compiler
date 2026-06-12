# Research: sources/gcc/gcc/testsuite/gcc.dg/Wlarger-than3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wlarger-than3` diagnostic behavior using the source pattern encoded in `Wlarger-than3.c`. Exercise -Wlarger-than= with a byte-size suffix. The harness fixes compiler mode with `-Wlarger-than=1MiB`.

## Important APIs/Data Structures
Macros: `MB`, `MiB`. Key source forms: array indexing or declarators.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wlarger-than=1MiB`. Skip rules are encoded in the test metadata to avoid unsupported configurations.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wlarger-than3` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wlarger-than=1MiB. `dg-skip-if` directives are present. Expected diagnostic counts: `warning=1`. Representative expected text: `size of .membibyte_plus_1. 1048577 bytes exceeds maximum object size 1048576`.
