# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object.c`. PR ????? - No warning on attempts to access free object Verify that freeing unallocated objects referenced either directly or through pointers is diagnosed.  In most cases this doesn't require optimization. The harness fixes compiler mode with `-Wall -Wfree-nonheap-object`.

## Important APIs/Data Structures
Typedefs: `intptr_t`, `size_t`. Named data structures/types: `Members`. Primary declared or defined functions: `free`, `malloc`, `realloc`, `sink`, `source`, `nowarn_free`, `warn_free_extern_arr`, `warn_free_extern_arr_offset`, `warn_free_cstint`, `warn_free_func`, `warn_free_string`, `warn_free_local_arr`. Key source forms: variadic declarations or macros, aggregate types, array indexing or declarators.

## Control Flow
Control flow is carried by 24 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wfree-nonheap-object`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wfree-nonheap-object. Expected diagnostic counts: `bogus=1`, `warning=20`. Representative expected text: `\\\[-Wfree-nonheap-object`; `\\\[-Wfree-nonheap-object`; `\\\[-Wfree-nonheap-object`.
