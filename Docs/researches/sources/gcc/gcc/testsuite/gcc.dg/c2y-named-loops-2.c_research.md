# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-named-loops-2.c

## Purpose
- This GCC `gcc.dg` test exercises `named loops` behavior in `c2y` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: N3355 - Named loops.

## Important APIs/Data Structures
- Entry points and helpers: `foo()` and `switch()`.

## Control Flow
- The translation unit defines 2 function body/bodies: `foo()` and `switch()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Concrete control constructs present in the file: switch x2, for x9, case x3.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x8, `dg-message` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `named loops` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `named loops` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c2y` with `-std=c2y -pedantic-errors`.
- `dg-error` expectations: 8 marker(s) anchor compiler output to this source.
- `dg-message` expectations: 1 marker(s) anchor compiler output to this source.
