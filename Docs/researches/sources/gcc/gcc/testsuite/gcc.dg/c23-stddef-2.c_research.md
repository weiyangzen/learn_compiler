# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-stddef-2.c

## Purpose
- This GCC `gcc.dg` test exercises `stddef` behavior in `c23` mode. It is a `dg-do preprocess` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test __STDC_VERSION_STDDEF_H__ in C23.

## Important APIs/Data Structures
- Headers under test: `<stddef.h>`.
- Preprocessor helpers include `__need_size_t` and `__need_NULL`.

## Control Flow
- This is a `dg-do preprocess` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

## Dependencies
- The file depends on GCC's `gcc.dg` DejaGnu harness and is compiled in `c23` mode.
- Source-level dependencies are limited to `<stddef.h>`.

## Integration Points
- This file integrates with the GCC C front end as a narrow regression/feature test for `stddef` semantics under `c23`.
- DejaGnu directives bind the source to the `gcc.dg` runner, so line-local annotations become part of the external test contract.
- For non-run cases, integration is mostly at parse, type-check, and diagnostic-emission time; no larger runtime subsystem is involved.
- Standard library headers are used specifically to verify that GCC's C23/C2Y header surface matches the front-end feature set being exercised.

## Risks
- Coverage is example-based: this test locks in a small set of `stddef` scenarios, so nearby corner cases can still regress without failing here.
- Expected diagnostics are brittle if wording, caret placement, or warning grouping changes even when semantics stay correct.
- Compile-only or assemble-only coverage cannot detect execution-time ABI or code-generation issues after the front end accepts the construct.

## Test/Build Signals
- Harness mode: `dg-do preprocess`.
- Language mode/options: `c23` with `-std=c23 -pedantic-errors -Wsystem-headers`.
