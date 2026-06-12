# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdeprecated-non-prototype-5.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdeprecated-non-prototype` diagnostic behavior using the source pattern encoded in `Wdeprecated-non-prototype-5.c`. The harness fixes compiler mode with `-Wdeprecated-non-prototype`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `__builtin_constant_p`, `g`, `__builtin_isfinite`. GCC/library built-ins under test: `__builtin_constant_p`, `__builtin_isfinite`.

## Control Flow
Control flow is carried by 2 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wdeprecated-non-prototype`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdeprecated-non-prototype` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wdeprecated-non-prototype. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
