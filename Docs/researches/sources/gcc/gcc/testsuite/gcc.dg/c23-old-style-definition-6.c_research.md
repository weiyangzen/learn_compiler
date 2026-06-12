# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-old-style-definition-6.c

## Purpose
- This GCC `gcc.dg` test exercises `old style definition` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test old-style function definitions not in C23: () gives a type with

## Important APIs/Data Structures
- Entry points and helpers: `void()` and `g()`.

## Control Flow
- The translation unit defines 2 function body/bodies: `void()` and `g()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x2, `dg-message` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `old style definition` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `old style definition` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23`.
- `dg-error` expectations: 2 marker(s) anchor compiler output to this source.
- `dg-message` expectations: 1 marker(s) anchor compiler output to this source.
