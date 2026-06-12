# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-unreachable-1.c

## Purpose
- This GCC `gcc.dg` test exercises `unreachable` behavior in `c23` mode. It is a `dg-do run` case whose main oracle comes from runtime execution plus any inline diagnostics. The leading comments frame it as: Test unreachable in <stddef.h> for C23.

## Important APIs/Data Structures
- Headers under test: `<stddef.h>`.
- Entry points and helpers: `main()`.
- GCC-specific mechanisms used here: GNU `__typeof__` type deduction.

## Control Flow
- The translation unit defines 1 function body/bodies: `main()`.
- Because this is a `dg-do run` test, successful execution is part of the oracle; control flow usually falls through helper functions and treats `__builtin_abort()` as the only failing branch.
- Concrete control constructs present in the file: if x1.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- Source-level dependencies are limited to `<stddef.h>`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `unreachable` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For run-mode cases, the compiled binary is also an integration point: execution must preserve the language semantics that the parser and type checker accepted.
- Standard library headers are used specifically to verify that GCC's C23/C2Y header surface matches the front-end feature set being exercised.

## Risks
- Coverage is example-based: this test locks in a small set of `unreachable` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Runtime oracles that rely on `__builtin_abort()` prove only the encoded paths, not broader behavioral equivalence across optimizers and targets.
- GNU extensions in the same file can blur whether a failure comes from the intended standard feature or from extension handling around it.

## Test/Build Signals
- Harness mode: `dg-do run`.
- Language mode/options: `c23` with `-std=c23 -pedantic-errors -O2`.
