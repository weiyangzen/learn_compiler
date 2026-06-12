# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object-3.c`. PR ????? - No warning on attempts to access free object Verify that freeing unallocated objects referenced indirectly through pointers obtained from function calls is diagnosed. The harness fixes compiler mode with `-O2 -Wall -Wfree-nonheap-object`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `free`, `memchr`, `strchr`, `sink`, `warn_free_memchr_ecarr`, `warn_free_memchr_ecarr_offset`, `warn_free_memchr_local_arr`, `warn_free_memchr_local_arr_offset`. Key source forms: variadic declarations or macros, array indexing or declarators, memory built-in call patterns.

## Control Flow
Control flow is carried by 4 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall -Wfree-nonheap-object`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall -Wfree-nonheap-object. Expected diagnostic counts: `warning=4`. Representative expected text: `\\\[-Wfree-nonheap-object`; `\\\[-Wfree-nonheap-object`; `\\\[-Wfree-nonheap-object`.
