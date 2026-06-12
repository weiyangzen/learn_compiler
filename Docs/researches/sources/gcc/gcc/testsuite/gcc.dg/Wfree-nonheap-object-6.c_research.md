# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object-6.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object-6.c`. Similar to Wfree-nonheap-object-5.c but with attribute artificial: verify that warnings for the same call site from distinct callers include the correct function names in the inlining stack. The harness fixes compiler mode with `-O1 -Wall`.

## Important APIs/Data Structures
Named data structures/types: `A`. Primary declared or defined functions: `f0`, `__builtin_free`, `f1`, `f2`, `foo`, `bar`. GCC/library built-ins under test: `__builtin_free`. Key source forms: attribute annotations, aggregate types, array indexing or declarators.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O1 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O1 -Wall. Expected diagnostic counts: `warning=1`. Representative expected text: `\\\[-Wfree-nonheap-object`.
