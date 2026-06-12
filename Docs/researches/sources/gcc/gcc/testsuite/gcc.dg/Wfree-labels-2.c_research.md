# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfree-labels-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfree-labels` diagnostic behavior using the source pattern encoded in `Wfree-labels-2.c`. The harness fixes compiler mode with `-std=c11 -pedantic -Wno-free-labels`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `g`. Key source forms: branching constructs that affect definite initialization or fallthrough analysis.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c11 -pedantic -Wno-free-labels`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfree-labels` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c11 -pedantic -Wno-free-labels. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
