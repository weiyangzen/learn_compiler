# Research: sources/gcc/gcc/testsuite/gcc.dg/Wlarger-than4.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wlarger-than4` diagnostic behavior using the source pattern encoded in `Wlarger-than4.c`. PR 90983/manual documents `-Wno-stack-usage` flag, but it is unrecognized The harness fixes compiler mode with `-Wall -Wlarger-than=123 -Wno-larger-than`.

## Important APIs/Data Structures
Key source forms: array indexing or declarators.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wlarger-than=123 -Wno-larger-than`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wlarger-than4` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wlarger-than=123 -Wno-larger-than. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
