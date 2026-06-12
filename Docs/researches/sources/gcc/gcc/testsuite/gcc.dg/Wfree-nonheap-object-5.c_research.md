# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-nonheap-object-5.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-nonheap-object` diagnostic behavior using the source pattern encoded in `Wfree-nonheap-object-5.c`. Similar to Wfree-nonheap-object-4.c but without system headers: verify that warnings for the same call site from distinct callers include the correct function names in the inlining stack. The harness fixes compiler mode with `-O2 -Wall`.

## Important APIs/Data Structures
Named data structures/types: `A`. Primary declared or defined functions: `f0`, `__builtin_free`, `f1`, `f2`, `foo`, `bar`. GCC/library built-ins under test: `__builtin_free`. Key source forms: aggregate types, array declarators with qualifiers or VLA forms.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-nonheap-object` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall. Expected diagnostic counts: `warning=1`. Representative expected text: `\\\[-Wfree-nonheap-object`.
