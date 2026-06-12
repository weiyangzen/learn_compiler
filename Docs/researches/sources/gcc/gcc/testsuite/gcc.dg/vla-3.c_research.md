# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-3.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-3.c`. Top-of-file intent notes include This used to crash as we did not preserve the correct type for __SIZE_TYPE__. See PR22439.. DejaGnu treats it as compile. Scenario-shaping options include -std=gnu99. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is foo.

## Important APIs/data structures
- Functions declared or defined: foo.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are foo. Visible statement structure includes 1 `return`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -std=gnu99. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-3.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 11 source lines, 228 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), VLA semantic coverage.
