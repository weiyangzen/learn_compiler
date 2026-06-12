# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-3.c`. PR c/83656 - missing -Wbuiltin-declaration-mismatch on declaration without prototype The harness fixes compiler mode with `-std=gnu17 -fpermissive -Wbuiltin-declaration-mismatch`.

## Important APIs/Data Structures
Typedefs: `size_t`. Named data structures/types: `S`. Primary declared or defined functions: `abort`, `exit`, `memcpy`, `memset`, `test_call_abort`, `test_call_exit`, `__builtin_exit`, `test_call_memcpy`, `test_init`, `test_assign`, `take_memcpy`, `take_any`. GCC/library built-ins under test: `__builtin_exit`. Key source forms: variadic declarations or macros, aggregate types, memory built-in call patterns.

## Control Flow
Control flow is carried by 6 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -fpermissive -Wbuiltin-declaration-mismatch`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. The file contains `xfail` metadata, indicating a known fragility or an expected temporary mismatch on some targets/configurations.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -fpermissive -Wbuiltin-declaration-mismatch. Expected diagnostic counts: `warning=18`. Representative expected text: `\\\[-Wbuiltin-declaration-mismatch]`; `too many arguments to built-in function .abort. expecting 0`; `too many arguments`.
