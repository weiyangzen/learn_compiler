# Research: sources/gcc/gcc/testsuite/gcc.dg/Wincompatible-pointer-types-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wincompatible-pointer-types` diagnostic behavior using the source pattern encoded in `Wincompatible-pointer-types-4.c`. The harness fixes compiler mode with `-std=c90 -pedantic-errors`.

## Important APIs/Data Structures
Primary declared or defined functions: `f1`. GCC/library built-ins under test: `__builtin_memcpy`, `__builtin_memcmp`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c90 -pedantic-errors`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wincompatible-pointer-types` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c90 -pedantic-errors. Expected diagnostic counts: `note=2`, `warning=1`. Representative expected text: `pointer type mismatch in conditional expression \\\[-Wincompatible-pointer-types\\\]`; `first expression has type 'void \\* \\(\\*\\)\\(void \\*,`; `second expression has type 'int \\(\\*\\)\\(const void \\*,`.
