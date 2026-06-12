# Research: sources/gcc/gcc/testsuite/gcc.dg/Wframe-address.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wframe-address` diagnostic behavior using the source pattern encoded in `Wframe-address.c`. The harness fixes compiler mode with `-Wframe-address`.

## Important APIs/Data Structures
Primary declared or defined functions: `main`, `test_builtin_frame_address`, `test_builtin_return_address`. GCC/library built-ins under test: `__builtin_frame_address`, `__builtin_return_address`. Key source forms: attribute annotations, array indexing or declarators.

## Control Flow
Control flow is carried by 3 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wframe-address`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wframe-address` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wframe-address. Expected diagnostic counts: `warning=16`. Representative expected text: `builtin_frame_address`; `builtin_frame_address`; `builtin_frame_address`.
