# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-imaginary-constants-11.c

## Purpose
- This GCC `gcc.dg` test exercises `imaginary constants` behavior in `gnu2y` mode. It is a `dg-do run` case whose main oracle comes from runtime execution plus any inline diagnostics. The leading comments frame it as: Test that integral imaginary constants are diagnosed in C2Y mode: -pedantic.

## Important APIs/Data Structures
- Entry points and helpers: `main()`.
- GCC-specific mechanisms used here: `__builtin_abort()` as the runtime failure path.

## Control Flow
- The translation unit defines 1 function body/bodies: `main()`.
- Because this is a `dg-do run` test, successful execution is part of the oracle; control flow usually falls through helper functions and treats `__builtin_abort()` as the only failing branch.
- Concrete control constructs present in the file: if x1.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-warning` x12.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `gnu2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Builtins are part of the dependency surface because the test uses compiler-recognized intrinsics as a precise pass/fail mechanism.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `imaginary constants` semantics under `gnu2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For run-mode cases, the compiled binary is also an integration point: execution must preserve the language semantics that the parser and type checker accepted.

## Risks
- Coverage is example-based: this test locks in a small set of `imaginary constants` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Runtime oracles that rely on `__builtin_abort()` prove only the encoded paths, not broader behavioral equivalence across optimizers and targets.

## Test/Build Signals
- Harness mode: `dg-do run`.
- Language mode/options: `gnu2y` with `-std=gnu2y -pedantic`.
- `dg-warning` expectations: 12 marker(s) anchor compiler output to this source.
- Runtime success is asserted implicitly by avoiding `__builtin_abort()`.
