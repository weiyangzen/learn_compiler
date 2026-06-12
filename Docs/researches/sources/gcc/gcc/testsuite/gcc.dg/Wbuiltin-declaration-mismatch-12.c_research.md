# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-12.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-12.c`. Verify that declaring the __clear_cache and __builtin_prefetch intrinsic functions with the wrong signature is diagnosed. The harness fixes compiler mode with `-Wbuiltin-declaration-mismatch -Wextra`.

## Important APIs/Data Structures
Primary declared or defined functions: `__clear_cache`, `__builtin_prefetch`. GCC/library built-ins under test: `__builtin_prefetch`. Key source forms: variadic declarations or macros.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wbuiltin-declaration-mismatch -Wextra`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wbuiltin-declaration-mismatch -Wextra. Expected diagnostic counts: `warning=2`. Representative expected text: `\\\[-Wbuiltin-declaration-mismatch`; `\\\[-Wbuiltin-declaration-mismatch`.
