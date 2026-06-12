# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/num-teams-1.c

## Purpose
Validates `num_teams` clause parsing and semantic restrictions on teams-based directives. In this file the main surface area is `teams`, `target`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`, `bar`, `baz`, `qux`, `corge`.
- OpenMP directive heads exercised: `teams`, `target`.

## Control Flow
- `foo`: uses `teams`; calls `num_teams`.
- `bar`: uses `target`; calls `num_teams`.
- `baz`: uses `teams`; calls `num_teams`, `fn`.
- `qux`: uses `target`; calls `num_teams`, `fn`.
- `corge`: uses `target`, `teams`; calls `num_teams`, `fn`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `teams`, `target`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
