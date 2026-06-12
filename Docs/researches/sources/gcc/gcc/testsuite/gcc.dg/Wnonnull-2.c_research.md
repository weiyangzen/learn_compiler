# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-2.c`. PR middle-end/80936 - bcmp, bcopy, and bzero not declared nonnull Verify that -Wnonnull is issued for calls with constant null pointers with no optimization. The harness fixes compiler mode with `-O0 -Wall`.

## Important APIs/Data Structures
Primary declared or defined functions: `zero0`, `__builtin_memset`, `zero1`, `__builtin_bzero`, `copy0`, `__builtin_memcpy`, `copy1`, `copy2`, `__builtin_bcopy`, `copy3`, `cmp0`, `__builtin_memcmp`. GCC/library built-ins under test: `__builtin_memset`, `__builtin_bzero`, `__builtin_memcpy`, `__builtin_bcopy`, `__builtin_memcmp`, `__builtin_bcmp`.

## Control Flow
Control flow is carried by 18 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O0 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O0 -Wall. Expected diagnostic counts: `warning=10`. Representative expected text: `\\\[-Wnonnull]`; `\\\[-Wnonnull]`; `\\\[-Wnonnull]`.
