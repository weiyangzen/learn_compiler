# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-4.c`. PR c/83656 - missing -Wbuiltin-declaration-mismatch on declaration without prototype The harness fixes compiler mode with `-std=gnu17 -Wbuiltin-declaration-mismatch`.

## Important APIs/Data Structures
Typedefs: `ptrdiff_t`, `size_t`, `SizeType`. Named data structures/types: `E`. Primary declared or defined functions: `abs`, `test_integer_conversion_abs`, `memset`, `test_integer_conversion_memset`, `__builtin_memset`, `fabs`, `fabsf`, `fabsl`, `test_real_conversion_fabs`, `pow`, `test_real_conversion_pow`, `memcpy`. GCC/library built-ins under test: `__builtin_abs`, `__builtin_memset`, `__builtin_fabsl`. Key source forms: enumeration types, memory built-in call patterns.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -Wbuiltin-declaration-mismatch`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. The file contains `xfail` metadata, indicating a known fragility or an expected temporary mismatch on some targets/configurations.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -Wbuiltin-declaration-mismatch. Expected diagnostic counts: `message=4`, `warning=23`. Representative expected text: `built-in .abs. declared here`; `.abs. argument 1 promotes to .unsigned int. where .int. is expected in a call to built-in function declared without prototype`; `.abs. argument 1 type is .unsigned int. where .int. is expected in a call to built-in function declared without prototype`.
