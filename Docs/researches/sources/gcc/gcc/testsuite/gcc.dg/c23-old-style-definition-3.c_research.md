# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-old-style-definition-3.c

## Purpose
- This GCC `gcc.dg` test exercises `old style definition` behavior in `c23` mode. It is a `dg-do compile` case whose main oracle comes from compile-time acceptance/rejection and inline diagnostics. The leading comments frame it as: Test old-style function definitions not in C23: warnings disabled

## Important APIs/Data Structures
- The file exposes no reusable API surface; the relevant interface is the translation-unit fragment itself, driven by DejaGnu directives and the `old style definition` syntax being compiled.

## Control Flow
- This is a `dg-do compile` test, so the primary control path is front-end parsing, constraint checking, and diagnostic matching rather than runtime behavior.
- There are no inline expected-diagnostic markers, so the harness outcome is determined by overall compile success or runtime success under the selected options.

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
- Language mode/options: `c23` with `-std=c23 -Wno-old-style-definition`.
