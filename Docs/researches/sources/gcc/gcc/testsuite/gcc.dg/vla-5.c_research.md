# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-5.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-5.c`. Scenario-shaping options include -std=c99 -pedantic-errors. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is foo1, foo2, foo3, foo4, foo5, foo6, foo7.

## Important APIs/data structures
- Functions declared or defined: foo1, foo2, foo3, foo4, foo5, foo6, foo7.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are foo1, foo2, foo3, foo4, foo5, foo6, foo7. Visible statement structure includes 2 `return`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -std=c99 -pedantic-errors. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-options` appears 1 time(s). `dg-warning` appears 2 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-5.c` is consumed as one standalone testsuite translation unit..

## Risks
The contract depends on exact diagnostic behavior, so wording or location changes can fail the test even if semantics are unchanged. VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 24 source lines, 644 bytes, 1 `dg-options` marker(s), 2 `dg-warning` marker(s), VLA semantic coverage.
