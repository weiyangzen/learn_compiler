# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmissing-attributes.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmissing-attributes` diagnostic behavior using the source pattern encoded in `Wmissing-attributes.c`. PR middle-end/81824 - Warn for missing attributes with function aliases The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Macros: `ATTR`. Primary declared or defined functions: `alias_no_const`, `target_const`, `target_malloc`, `target_leaf`, `target_noclone`, `target_noipa`, `target_noinline`, `target_nothrow`, `target_weak`, `target_nothrow_weak`, `target_cold`. GCC/library built-ins under test: `__builtin_malloc`. Key source forms: attribute annotations.

## Control Flow
Control flow is carried by 10 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmissing-attributes` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `message=5`, `warning=6`. Representative expected text: `.alias_no_const. target declared here`; `.alias_no_const. specifies less restrictive attribute than its target .target_const.: .const.`; `.alias_no_malloc. target declared here`.
