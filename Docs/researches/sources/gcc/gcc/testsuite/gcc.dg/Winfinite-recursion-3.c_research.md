# Research: sources/gcc/gcc/testsuite/gcc.dg/Winfinite-recursion-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Winfinite-recursion` diagnostic behavior using the source pattern encoded in `Winfinite-recursion-3.c`. PR c/104633 The harness fixes compiler mode with `-Winfinite-recursion`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `memcmp`, `__builtin_memcmp`, `foo`. GCC/library built-ins under test: `__builtin_memcmp`. Key source forms: attribute annotations, memory built-in call patterns.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Winfinite-recursion`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Winfinite-recursion` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Winfinite-recursion. Expected diagnostic counts: `bogus=2`. Representative expected text: `infinite recursion detected`; `recursive call`.
