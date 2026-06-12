# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-nullptr-3.c

## Purpose
- This GCC `gcc.dg` test exercises `nullptr` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test wrong usage of C23 nullptr.

## Important APIs/Data Structures
- Named data shapes in the file: `nullptr_t` typedef.
- Entry points and helpers: `test1()`, `test2()`, and `test3()`.
- GCC-specific mechanisms used here: GNU `__typeof__` type deduction and GNU `__auto_type` inference.

## Control Flow
- The translation unit defines 3 function body/bodies: `test1()`, `test2()`, and `test3()`.
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Concrete control constructs present in the file: switch x1.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x29, `dg-message` x1.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `nullptr` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `nullptr` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.
- GNU extensions in the same file can blur whether a failure comes from the intended standard feature or from extension handling around it.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23 -pedantic-errors -Wall -Wextra -Wno-unused-variable`.
- `dg-error` expectations: 29 marker(s) anchor compiler output to this source.
- `dg-message` expectations: 1 marker(s) anchor compiler output to this source.
