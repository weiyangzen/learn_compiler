# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-tag-alias-3.c

## Purpose
- This GCC `gcc.dg` test exercises `tag alias` behavior in `c23` mode. It is a `dg-do run { target lto` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: These tests check that definitions of enums with the same underlying type can alias, even when they are not compatible.

## Important APIs/Data Structures
- Named data shapes in the file: `enum bar` and `enum foo`.
- Entry points and helpers: `test_bar()` and `main()`.
- GCC-specific mechanisms used here: `__builtin_abort()` as the runtime failure path.

## Control Flow
- The translation unit defines 2 function body/bodies: `test_bar()` and `main()`.
- This is a `dg-do run { target lto` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- Concrete control constructs present in the file: if x1.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- The test is largely self-contained and relies on core language parsing more than library headers.
- Builtins are part of the dependency surface because the test uses compiler-recognized intrinsics as a precise pass/fail mechanism.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `tag alias` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.

## Risks
- Coverage is example-based: this test locks in a small set of `tag alias` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do run { target lto`.
- Language mode/options: `c23` with `-std=c23 -O2`.
- Runtime success is asserted implicitly by avoiding `__builtin_abort()`.
