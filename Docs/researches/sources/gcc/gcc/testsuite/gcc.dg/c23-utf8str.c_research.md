# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-utf8str.c

## Purpose
- This GCC `gcc.dg` test exercises `c23-utf8str` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test initialization by UTF-8 string literal in C23.

## Important APIs/Data Structures
- Named data shapes in the file: `char8_t` typedef, `char16_t` typedef, `char32_t` typedef, and `wchar_t` typedef.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Diagnostic annotations directly shape the flow of the test oracle via `dg-error` x6.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Harness gating/options add environmental dependencies: `wchar`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `c23-utf8str` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `c23-utf8str` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Target gating reduces portability of the signal; unsupported targets may skip or xfail, leaving gaps in continuous coverage.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do compile`.
- Language mode/options: `c23` with `-std=c23`.
- `dg-require-effective-target` constraints: `wchar`.
- `dg-error` expectations: 6 marker(s) anchor compiler output to this source.
