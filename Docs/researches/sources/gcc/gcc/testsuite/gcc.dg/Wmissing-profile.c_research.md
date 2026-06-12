# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmissing-profile.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmissing-profile` diagnostic behavior using the source pattern encoded in `Wmissing-profile.c`. PR gcov-profile/86957 The harness fixes compiler mode with `-fprofile-use`.

## Important APIs/Data Structures
Primary declared or defined functions: `foo`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-fprofile-use`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmissing-profile` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -fprofile-use. Expected diagnostic counts: `warning=1`. Representative expected text: `profile count data file not found`.
