# Research: sources/gcc/gcc/testsuite/gcc.dg/Wc90-c99-compat-10.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wc90-c99-compat` diagnostic behavior using the source pattern encoded in `Wc90-c99-compat-10.c`. PR c/85318 The harness fixes compiler mode with `-std=gnu11 -Wc90-c99-compat -pedantic-errors`.

## Important APIs/Data Structures
Primary declared or defined functions: `bar`, `foo`.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu11 -Wc90-c99-compat -pedantic-errors`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wc90-c99-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu11 -Wc90-c99-compat -pedantic-errors. Expected diagnostic counts: `warning=1`. Representative expected text: `ISO C90 does not support .for. loop`.
