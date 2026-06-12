# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-if-decls-3.c

## Purpose
- This GCC `gcc.dg` test exercises `if decls` behavior in `c2y` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: N3356 - if declarations. PR c/117019 Test C2Y if declarations. Invalid usages.

## Important APIs/Data Structures
- Entry points and helpers: `g()`.
- GCC-specific mechanisms used here: GNU `__attribute__` annotations.

## Control Flow
- The translation unit defines 1 function body/bodies: `g()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Concrete control constructs present in the file: switch x22.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x24, `dg-warning` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `if decls` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `if decls` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.
- GNU extensions in the same file can blur whether a failure comes from the intended standard feature or from extension handling around it.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c2y` with `-std=c2y`.
- `dg-error` expectations: 24 marker(s) anchor compiler output to this source.
- `dg-warning` expectations: 1 marker(s) anchor compiler output to this source.
