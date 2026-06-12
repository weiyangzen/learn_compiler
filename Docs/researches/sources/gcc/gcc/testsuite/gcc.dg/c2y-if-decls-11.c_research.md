# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-if-decls-11.c

## Purpose
- This GCC `gcc.dg` test exercises `if decls` behavior in `c2y` mode. It is a `dg-do run` case whose main oracle comes from runtime execution plus any inline diagnostics. The leading comments frame it as: N3356 - if declarations. PR c/117019 Test C2Y if declarations. Valid usages.

## Important APIs/Data Structures
- Named data shapes in the file: `enum E`.
- Entry points and helpers: `get()`, `foo()`, `simple()`, `switch()`, `expr()`, and `main()`.
- GCC-specific mechanisms used here: `__builtin_abort()` as the runtime failure path, GNU `__typeof__` type deduction, and GNU `__attribute__` annotations.

## Control Flow
- The translation unit defines 6 function body/bodies: `get()`, `foo()`, `simple()`, `switch()`, `expr()`, and `main()`.
- Because this is a `dg-do run` test, successful execution is part of the oracle; control flow usually falls through helper functions and treats `__builtin_abort()` as the only failing branch.
- Concrete control constructs present in the file: switch x24, case x18.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Harness gating/options add environmental dependencies: `sync_int_long`.
- Builtins are part of the dependency surface because the test uses compiler-recognized intrinsics as a precise pass/fail mechanism.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `if decls` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For run-mode cases, the compiled binary is also an integration point: execution must preserve the language semantics that the parser and type checker accepted.

## Risks
- Coverage is example-based: this test locks in a small set of `if decls` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Target gating reduces portability of the signal; unsupported targets may skip or xfail, leaving gaps in continuous coverage.
- Runtime oracles that rely on `__builtin_abort()` prove only the encoded paths, not broader behavioral equivalence across optimizers and targets.
- GNU extensions in the same file can blur whether a failure comes from the intended standard feature or from extension handling around it.

## Test/Build Signals
- Harness mode: `dg-do run`.
- Language mode/options: `c2y` with `-std=c2y -pedantic-errors`.
- `dg-require-effective-target` constraints: `sync_int_long`.
- Runtime success is asserted implicitly by avoiding `__builtin_abort()`.
