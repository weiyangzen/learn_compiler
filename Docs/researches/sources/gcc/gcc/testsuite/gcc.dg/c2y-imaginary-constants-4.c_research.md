# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-imaginary-constants-4.c

## Purpose
- This GCC `gcc.dg` test exercises `imaginary constants` behavior in `c2y` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test that imaginary constants are accepted in C2Y mode: compat warnings.

## Important APIs/Data Structures
- The file exposes no reusable API surface; the relevant interface is the translation-unit fragment itself, driven by DejaGnu directives and the `imaginary constants` syntax being compiled.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-warning` x12.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Harness gating/options add environmental dependencies: `float32`, `float64`, `float32x`, `float32`, `float32x`, and `float64`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `imaginary constants` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `imaginary constants` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Target gating reduces portability of the signal; unsupported targets may skip or xfail, leaving gaps in continuous coverage.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c2y` with `-std=c2y -Wc23-c2y-compat`.
- `dg-require-effective-target` constraints: `float32`, `float32x`, and `float64`.
- `dg-warning` expectations: 12 marker(s) anchor compiler output to this source.
