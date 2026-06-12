# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-incomplete-5.c

## Purpose
- This GCC `gcc.dg` test exercises `incomplete` behavior in `c2y` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test tentative definitions with incomplete type: OK in C2y with internal

## Important APIs/Data Structures
- Named data shapes in the file: `struct s1`, `struct s2`, and `struct u1`.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x5, `dg-warning` x3.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `incomplete` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `incomplete` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c2y` with `-std=c2y -pedantic-errors -Wc23-c2y-compat`.
- `dg-error` expectations: 5 marker(s) anchor compiler output to this source.
- `dg-warning` expectations: 3 marker(s) anchor compiler output to this source.
