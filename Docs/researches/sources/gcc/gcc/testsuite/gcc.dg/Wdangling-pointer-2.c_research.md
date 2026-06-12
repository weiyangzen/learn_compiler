# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdangling-pointer-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdangling-pointer` diagnostic behavior using the source pattern encoded in `Wdangling-pointer-2.c`. Exercise conditional C-only uses of dangling pointers with optimization. The harness fixes compiler mode with `-O2 -Wall`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `memchr`, `strchr`, `sink`, `nowarn_compound_literal`, `warn_maybe_compound_literal`, `warn_maybe_compound_literal_memchr`, `warn_maybe_array`, `warn_maybe_array_memchr`. GCC/library built-ins under test: `__builtin_memchr`. Key source forms: variadic declarations or macros, array indexing or declarators, memory built-in call patterns.

## Control Flow
Control flow is carried by 13 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdangling-pointer` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall. Expected diagnostic counts: `warning=4`. Representative expected text: `dangling pointer \('p' \)?to an unnamed temporary may be used`; `dangling pointer 'p' to an unnamed temporary may be used`; `dangling pointer \('p' \)?to 'b' may be used`.
