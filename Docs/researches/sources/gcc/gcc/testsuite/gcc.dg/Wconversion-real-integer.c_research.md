# Research: sources/gcc/gcc/testsuite/gcc.dg/Wconversion-real-integer.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wconversion-real-integer` diagnostic behavior using the source pattern encoded in `Wconversion-real-integer.c`. Test for diagnostics for Wconversion between floating-point and integers. The harness fixes compiler mode with `-std=c99 -Wconversion -fno-trapping-math`.

## Important APIs/Data Structures
Primary declared or defined functions: `fsi`, `fui`, `ffloat`, `fdouble`, `h`, `fss`, `fus`, `fsc`, `fuc`, `h2`. Headers: `limits.h`.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=c99 -Wconversion -fno-trapping-math`. Effective-target gating: `int32plus`, `double64plus`. Skip rules are encoded in the test metadata to avoid unsupported configurations.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wconversion-real-integer` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=c99 -Wconversion -fno-trapping-math. `dg-require-effective-target`: int32plus, double64plus. `dg-skip-if` directives are present. Expected diagnostic counts: `warning=34`. Representative expected text: `conversion`; `conversion`; `conversion`.
