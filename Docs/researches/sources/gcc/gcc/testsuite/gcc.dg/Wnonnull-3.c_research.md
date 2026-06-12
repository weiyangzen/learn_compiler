# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wnonnull` diagnostic behavior using the source pattern encoded in `Wnonnull-3.c`. PR middle-end/80936 - bcmp, bcopy, and bzero not declared nonnull Verify that with optimization, -Wnonnull is issued for calls with non-constant arguments determined to be null. The harness fixes compiler mode with `-O2 -Wall`.

## Important APIs/Data Structures
Macros: `NOIPA`. Primary declared or defined functions: `zero0`, `zero1`, `copy0`, `copy1`, `copy2`, `copy3`, `cmp0`, `cmp1`, `cmp2`, `cmp3`, `cmp4`, `cmp5`. GCC/library built-ins under test: `__builtin_memset`, `__builtin_bzero`, `__builtin_memcpy`, `__builtin_bcopy`, `__builtin_memcmp`, `__builtin_bcmp`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 18 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wnonnull` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall. Expected diagnostic counts: `warning=10`. Representative expected text: `\\\[-Wnonnull]`; `\\\[-Wnonnull]`; `\\\[-Wnonnull]`.
