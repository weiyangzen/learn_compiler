# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-tag-bitfields-1.c

## Purpose
- This GCC `gcc.dg` test exercises `tag bitfields` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics.

## Important APIs/Data Structures
- Named data shapes in the file: `struct bar0`, `struct bar1`, and `struct bar2`.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x12.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Harness gating/options add environmental dependencies: `int32plus`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `tag bitfields` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `tag bitfields` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Target gating reduces portability of the signal; unsupported targets may skip or xfail, leaving gaps in continuous coverage.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23`.
- `dg-require-effective-target` constraints: `int32plus`.
- `dg-error` expectations: 12 marker(s) anchor compiler output to this source.
