# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-8.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-8.c`. Top-of-file intent notes include Radar 4336222. DejaGnu treats it as compile. Scenario-shaping options include -std=c99 -pedantic-errors. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is new_i, bar1, foo, foo1, foo2.

## Important APIs/data structures
- Functions declared or defined: new_i, bar1, foo, foo1, foo2.
- `extern` contracts: bar, bar1.
- Struct types: s.
- File-scope objects or declaration anchors: a, i.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are new_i, bar1, foo, foo1, foo2. Visible statement structure includes 1 `return`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -std=c99 -pedantic-errors. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-error` appears 1 time(s). `dg-message` appears 2 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-8.c` is consumed as one standalone testsuite translation unit..

## Risks
The contract depends on exact diagnostic behavior, so wording or location changes can fail the test even if semantics are unchanged. VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 34 source lines, 1023 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s), 2 `dg-message` marker(s), VLA semantic coverage.
