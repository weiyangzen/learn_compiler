# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdeprecated-non-prototype-4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdeprecated-non-prototype` diagnostic behavior using the source pattern encoded in `Wdeprecated-non-prototype-4.c`. The harness fixes compiler mode with `-std=gnu17 -Wc11-c23-compat -Wno-deprecated-non-prototype`.

## Important APIs/Data Structures
Primary declared or defined functions: `f1`, `f2`, `g`.

## Control Flow
Control flow is carried by 3 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -Wc11-c23-compat -Wno-deprecated-non-prototype`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdeprecated-non-prototype` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -Wc11-c23-compat -Wno-deprecated-non-prototype. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
