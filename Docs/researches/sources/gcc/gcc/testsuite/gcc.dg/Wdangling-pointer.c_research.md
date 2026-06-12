# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdangling-pointer.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdangling-pointer` diagnostic behavior using the source pattern encoded in `Wdangling-pointer.c`. Exercise basic C-only cases of -Wdangling-pointer. The harness fixes compiler mode with `-O0 -Wall`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `memchr`, `strchr`, `sink`, `nowarn_compound_literal`, `warn_compound_literal`, `warn_store_compound_literal`, `warn_store_vla`. GCC/library built-ins under test: `__builtin_memchr`. Key source forms: variadic declarations or macros, array indexing or declarators, memory built-in call patterns.

## Control Flow
Control flow is carried by 13 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O0 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdangling-pointer` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. The file contains `xfail` metadata, indicating a known fragility or an expected temporary mismatch on some targets/configurations.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O0 -Wall. Expected diagnostic counts: `message=4`, `warning=6`. Representative expected text: `unnamed temporary`; `using dangling pointer 'p' to an unnamed temporary`; `unnamed temporary`.
