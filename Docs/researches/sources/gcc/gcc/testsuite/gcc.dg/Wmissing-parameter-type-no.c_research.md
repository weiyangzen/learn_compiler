# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmissing-parameter-type-no.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmissing-parameter-type-no` diagnostic behavior using the source pattern encoded in `Wmissing-parameter-type-no.c`. Test that we can disable -Wmissing-parameter-type The harness fixes compiler mode with `-Wall -Wextra -Wno-missing-parameter-type -std=gnu89`.

## Important APIs/Data Structures
Primary declared or defined functions: `foo`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wextra -Wno-missing-parameter-type -std=gnu89`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmissing-parameter-type-no` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wextra -Wno-missing-parameter-type -std=gnu89. Expected diagnostic counts: `bogus=1`. Representative expected text: `type of 'bar' defaults to 'int'`.
