# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object-2.c`. PR ????? - No warning on attempts to access free object Verify that attempting to reallocate unallocated objects referenced either directly or through pointers is diagnosed. The harness fixes compiler mode with `-O2 -Wall -Wfree-nonheap-object`.

## Important APIs/Data Structures
Typedefs: `size_t`. Primary declared or defined functions: `free`, `alloca`, `realloc`, `sink`, `nowarn_realloc`, `test_realloc_offset`, `warn_realloc_extern_arr`, `warn_realloc_extern_arr_offset`, `warn_realloc_string`, `warn_realloc_alloca`, `warn_realloc_local_arr`, `warn_realloc_vla`. Key source forms: variadic declarations or macros, array indexing or declarators.

## Control Flow
Control flow is carried by 20 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall -Wfree-nonheap-object`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall -Wfree-nonheap-object. Expected diagnostic counts: `warning=22`. Representative expected text: `'realloc' called on pointer 'p2' with nonzero offset 1`; `'realloc' called on unallocated object 'ecarr'`; `\\\[-Wfree-nonheap-object`.
