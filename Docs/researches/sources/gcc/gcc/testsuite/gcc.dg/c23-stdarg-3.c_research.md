# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-stdarg-3.c

## Purpose
- This GCC `gcc.dg` test exercises `stdarg` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test C23 variadic functions with no named parameters. Compilation tests,

## Important APIs/Data Structures
- The file exposes no reusable API surface; the relevant interface is the translation-unit fragment itself, driven by DejaGnu directives and the `stdarg` syntax being compiled.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x4, `dg-message` x4.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `stdarg` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `stdarg` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23 -pedantic-errors`.
- `dg-error` expectations: 4 marker(s) anchor compiler output to this source.
- `dg-message` expectations: 4 marker(s) anchor compiler output to this source.
