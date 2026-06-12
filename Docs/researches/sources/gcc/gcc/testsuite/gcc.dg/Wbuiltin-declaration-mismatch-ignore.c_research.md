# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-ignore.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch-ignore` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-ignore.c`. Check -Wbuiltin-declaration-mismatch can be ignored with pragma. The harness fixes compiler mode with `-Wno-implicit-function-declaration -Wno-int-conversion -Wbuiltin-declaration-mismatch`.

## Important APIs/Data Structures
Primary declared or defined functions: `foo`, `sscanf`. Key source forms: pragma-based diagnostic state changes.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wno-implicit-function-declaration -Wno-int-conversion -Wbuiltin-declaration-mismatch`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch-ignore` path. It also exercises pragma-driven warning state transitions, so pragma handling and warning classification are part of the integration surface.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wno-implicit-function-declaration -Wno-int-conversion -Wbuiltin-declaration-mismatch. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
