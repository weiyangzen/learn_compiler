# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-labels-3.c

## Purpose
- This GCC `gcc.dg` test exercises `labels` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Tests for labels before declarations and at ends of compound statements in combination with attributes.

## Important APIs/Data Structures
- Entry points and helpers: `f()`, `g()`, and `h()`.
- GCC-specific mechanisms used here: GNU `__attribute__` annotations.

## Control Flow
- The translation unit defines 3 function body/bodies: `f()`, `g()`, and `h()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Concrete control constructs present in the file: if x1, goto x6.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-warning` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `labels` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `labels` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.
- GNU extensions in the same file can blur whether a failure comes from the intended standard feature or from extension handling around it.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23 -Wall`.
- `dg-warning` expectations: 1 marker(s) anchor compiler output to this source.
