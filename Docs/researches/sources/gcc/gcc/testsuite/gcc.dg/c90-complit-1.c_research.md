# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-complit-1.c

## Purpose
- This GCC `gcc.dg` test exercises `complit` behavior in `iso9899:1990` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test for compound literals: in C99 only. Origin: Joseph Myers <jsm28@cam.ac.uk>

## Important APIs/Data Structures
- Named data shapes in the file: `struct s` and `struct u`.
- Entry points and helpers: `foo()`.

## Control Flow
- The translation unit defines 1 function body/bodies: `foo()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x4, `dg-bogus` x4.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `iso9899:1990` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `complit` semantics under `iso9899:1990`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `complit` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `iso9899:1990` with `-std=iso9899:1990 -pedantic-errors`.
- `dg-error` expectations: 4 marker(s) anchor compiler output to this source.
- `dg-bogus` expectations: 4 marker(s) anchor compiler output to this source.
