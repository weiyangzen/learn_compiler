# Research: sources/gcc/gcc/testsuite/gcc.dg/c2y-pointer-1.c

## Purpose
- This GCC `gcc.dg` test exercises `pointer` behavior in `c2y` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test C2y constraints on pointer conversions.

## Important APIs/Data Structures
- Headers under test: `<stddef.h>`, `<stdint.h>`.
- Named data shapes in the file: `struct s`, `struct sp`, and `struct t`.
- Entry points and helpers: `f()` and `g()`.

## Control Flow
- The translation unit defines 2 function body/bodies: `f()` and `g()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x24, `dg-message` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c2y` mode.
- Source-level dependencies are limited to `<stddef.h>` and `<stdint.h>`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `pointer` semantics under `c2y`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.
- Standard library headers are used specifically to verify that GCC's C23/C2Y header surface matches the front-end feature set being exercised.

## Risks
- Coverage is example-based: this test locks in a small set of `pointer` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c2y` with `-std=c2y -pedantic-errors`.
- `dg-error` expectations: 24 marker(s) anchor compiler output to this source.
- `dg-message` expectations: 1 marker(s) anchor compiler output to this source.
