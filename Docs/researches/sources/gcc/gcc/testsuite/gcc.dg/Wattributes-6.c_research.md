# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattributes-6.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wattributes` diagnostic behavior using the source pattern encoded in `Wattributes-6.c`. The harness fixes compiler mode with `-Wall -Wattributes -ftrack-macro-expansion=0`.

## Important APIs/Data Structures
Macros: `ATTR`. Named data structures/types: `ATTR`. Primary declared or defined functions: `call_noret1`, `fnoret1`, `call_noret2`, `fnoret2`. GCC/library built-ins under test: `__builtin_abort`. Key source forms: attribute annotations, aggregate types.

## Control Flow
Control flow is carried by 8 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wattributes -ftrack-macro-expansion=0`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wattributes` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wattributes -ftrack-macro-expansion=0. Expected diagnostic counts: `message=18`, `note=11`, `warning=61`. Representative expected text: `attribute ignored`; `ignoring attribute .packed. because it conflicts with attribute .aligned.`; `previous declaration here`.
