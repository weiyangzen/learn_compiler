# Research: sources/gcc/gcc/testsuite/gcc.dg/Wc90-c99-compat-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wc90-c99-compat` diagnostic behavior using the source pattern encoded in `Wc90-c99-compat-3.c`. The harness fixes compiler mode with `-std=gnu11 -Wc90-c99-compat -pedantic-errors`.

## Important APIs/Data Structures
Macros: `V`, `F`. Named data structures/types: `A`, `S`. Primary declared or defined functions: `foo`, `fn1`, `fn2`, `fn3`, `fn4`, `fn5`, `fn6`, `F`, `fn7`. GCC/library built-ins under test: `__builtin_complex`. Key source forms: complex-number types, boolean scalar types, variadic declarations or macros, enumeration types, aggregate types, array declarators with qualifiers or VLA forms.

## Control Flow
Control flow is carried by 6 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu11 -Wc90-c99-compat -pedantic-errors`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wc90-c99-compat` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu11 -Wc90-c99-compat -pedantic-errors. Expected diagnostic counts: `warning=18`. Representative expected text: `ISO C90 does not support boolean types`; `ISO C90 does not support complex types`; `ISO C90 does not support .long long.`.
