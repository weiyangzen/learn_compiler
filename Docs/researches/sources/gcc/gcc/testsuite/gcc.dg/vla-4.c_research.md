# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-4.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-4.c`. Top-of-file intent notes include PR c/18740. DejaGnu treats it as run. Scenario-shaping options include -std=c99 -pedantic-errors. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is foo, foo6, main.

## Important APIs/data structures
- Functions declared or defined: foo, foo6, main.
- File-scope objects or declaration anchors: i.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are foo, foo6, main. Visible statement structure includes 8 `if`, 11 `return`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -std=c99 -pedantic-errors. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-4.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 48 source lines, 1273 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), VLA semantic coverage.
