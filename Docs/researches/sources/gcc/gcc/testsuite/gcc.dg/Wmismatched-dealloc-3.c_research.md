# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmismatched-dealloc-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmismatched-dealloc` diagnostic behavior using the source pattern encoded in `Wmismatched-dealloc-3.c`. Verify that Glibc <stdlib.h> declarations are handled correctly The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Macros: `A`. Typedefs: `size_t`. Primary declared or defined functions: `free`, `calloc`, `malloc`, `realloc`, `aligned_alloc`, `reallocarray`, `A`, `dealloc`, `alloc`, `sink`, `source`, `test_builtin_aligned_alloc`. GCC/library built-ins under test: `__builtin_free`, `__builtin_aligned_alloc`, `__builtin_realloc`, `__builtin_calloc`, `__builtin_malloc`, `__builtin_strdup`, `__builtin_strndup`. Key source forms: attribute annotations, variadic declarations or macros.

## Control Flow
Control flow is carried by 4 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmismatched-dealloc` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `message=4`, `warning=5`. Representative expected text: `returned from '__builtin_aligned_alloc'`; `'dealloc' called on pointer returned from a mismatched allocation function`; `returned from 'aligned_alloc'`.
