# Research: sources/gcc/gcc/testsuite/gcc.dg/Wcalloc-transposed-args-1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wcalloc-transposed-args` diagnostic behavior using the source pattern encoded in `Wcalloc-transposed-args-1.c`. The harness fixes compiler mode with `-Wcalloc-transposed-args`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `free`, `foo`, `__builtin_free`, `myfree`. GCC/library built-ins under test: `__builtin_calloc`, `__builtin_free`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wcalloc-transposed-args`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wcalloc-transposed-args` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wcalloc-transposed-args. Expected diagnostic counts: `message=7`, `warning=7`. Representative expected text: `'__builtin_calloc' sizes specified with 'sizeof' in the earlier argument and not in the later argument`; `earlier argument should specify number of elements, later size of each element`; `'__builtin_calloc' sizes specified with 'sizeof' in the earlier argument and not in the later argument`.
