# Research: sources/gcc/gcc/testsuite/gcc.dg/Wframe-larger-than-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wframe-larger-than` diagnostic behavior using the source pattern encoded in `Wframe-larger-than-3.c`. PR 90983/manual documents `-Wno-stack-usage` flag, but it is unrecognized The harness fixes compiler mode with `-Wall -Wframe-larger-than=123 -Wno-frame-larger-than`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `g`. Key source forms: array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wframe-larger-than=123 -Wno-frame-larger-than`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wframe-larger-than` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wframe-larger-than=123 -Wno-frame-larger-than. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
