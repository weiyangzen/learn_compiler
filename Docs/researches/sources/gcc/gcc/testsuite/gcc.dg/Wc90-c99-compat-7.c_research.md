# Research: sources/gcc/gcc/testsuite/gcc.dg/Wc90-c99-compat-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wc90-c99-compat` diagnostic behavior using the source pattern encoded in `Wc90-c99-compat-7.c`. The harness fixes compiler mode with `-std=gnu90 -Wpedantic -Wc90-c99-compat -Wno-long-long -Wno-declaration-after-statement -Wno-vla`.

## Important APIs/Data Structures
Primary declared or defined functions: `fn3`, `fn7`. Key source forms: array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu90 -Wpedantic -Wc90-c99-compat -Wno-long-long -Wno-declaration-after-statement -Wno-vla`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wc90-c99-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu90 -Wpedantic -Wc90-c99-compat -Wno-long-long -Wno-declaration-after-statement -Wno-vla. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
