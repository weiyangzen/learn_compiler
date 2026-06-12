# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmismatched-dealloc-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmismatched-dealloc` diagnostic behavior using the source pattern encoded in `Wmismatched-dealloc-2.c`. PR middle-end/94527 - Add an attribute that marks a function as freeing an object Verify that attribute malloc with one or two arguments has the expected effect on diagnostics. The harness fixes compiler mode with `-Wall -ftrack-macro-expansion=0`.

## Important APIs/Data Structures
Macros: `A`. Typedefs: `size_t`, `A`, `B`. Named data structures/types: `A`, `B`. Primary declared or defined functions: `alloc_A`, `alloc_B`, `realloc_A`, `realloc_B`, `dealloc`, `alloc`, `sink`, `source`, `test_alloc_A`, `__builtin_free`, `test_realloc_A`, `test_realloc`. GCC/library built-ins under test: `__builtin_free`, `__builtin_realloc`. Key source forms: attribute annotations, variadic declarations or macros, aggregate types.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -ftrack-macro-expansion=0`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmismatched-dealloc` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-options`: -Wall -ftrack-macro-expansion=0. Expected diagnostic counts: `message=3`, `warning=3`. Representative expected text: `returned from 'alloc_A'`; `'dealloc' called on pointer returned from a mismatched allocation function`; `returned from 'realloc_A'`.
