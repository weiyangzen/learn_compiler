# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object-7.c`. The harness fixes compiler mode with `-O2 -Wfree-nonheap-object`.

## Important APIs/Data Structures
Named data structures/types: `local_caches`. Primary declared or defined functions: `libtrace_ocache_free`. Key source forms: aggregate types.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wfree-nonheap-object`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wfree-nonheap-object. Expected diagnostic counts: `warning=1`. Representative expected text: `called on pointer (?:(?!PHI).)*nonzero offset`.
