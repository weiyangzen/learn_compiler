# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-imaginary-constants-3.c

## Purpose
- This GCC `gcc.dg` test exercises `imaginary constants` behavior in `c2y` mode. It is a `dg-do run` case whose main oracle comes from runtime execution plus any inline diagnostics. The leading comments frame it as: Test that imaginary constants are accepted in C2Y mode: -pedantic.

## Important APIs/Data Structures
- Headers under test: `<c23-imaginary-constants-3.c>`.

## Control Flow
- Because this is a `dg-do run` test, successful execution is part of the oracle; control flow usually falls through helper functions and treats `__builtin_abort()` as the only failing branch.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- Source-level dependencies are limited to `<c23-imaginary-constants-3.c>`.
- Harness gating/options add environmental dependencies: `float32`, `float64`, `float32x`, `float32`, `float32x`, and `float64`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `imaginary constants` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For run-mode cases, the compiled binary is also an integration point: execution must preserve the language semantics that the parser and type checker accepted.

## Risks
- Coverage is example-based: this test locks in a small set of `imaginary constants` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Target gating reduces portability of the signal; unsupported targets may skip or xfail, leaving gaps in continuous coverage.
- Runtime oracles that rely on `__builtin_abort()` prove only the encoded paths, not broader behavioral equivalence across optimizers and targets.

## Test/Build Signals
- Harness mode: `dg-do run`.
- Language mode/options: `c2y` with `-std=c2y -pedantic`.
- `dg-require-effective-target` constraints: `float32`, `float32x`, and `float64`.
