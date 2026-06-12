# Research: sources/gcc/gcc/testsuite/gcc.dg/Wincompatible-pointer-types.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wincompatible-pointer-types` diagnostic behavior using the source pattern encoded in `Wincompatible-pointer-types.c`. PR c/58286 The harness fixes compiler mode with `-Wno-incompatible-pointer-types`.

## Important APIs/Data Structures
Primary declared or defined functions: `fn2`, `fn1`, `int`.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wno-incompatible-pointer-types`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wincompatible-pointer-types` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wno-incompatible-pointer-types. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
