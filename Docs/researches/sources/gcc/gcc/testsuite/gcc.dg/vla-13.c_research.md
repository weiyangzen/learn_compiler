# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-13.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-13.c`. Top-of-file intent notes include Test for VLA size evaluation; see PR 35198., Origin: Joseph Myers <joseph@codesourcery.com>. DejaGnu treats it as run. Scenario-shaping options include -std=c99. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is exit, abort, f1, f1c, f2, f2c, f3, f3c, f4, f4c, and 2 more.

## Important APIs/data structures
- Functions declared or defined: exit, abort, f1, f1c, f2, f2c, f3, f3c, f4, f4c, f5c, main.
- `extern` contracts: exit, abort.
- File-scope objects or declaration anchors: i, p.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are exit, abort, f1, f1c, f2, f2c, f3, f3c, and 4 more. Visible statement structure includes 9 `if`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation. Wrong-code or semantic mismatches terminate through `abort`-style calls, turning a subtle compiler issue into a hard test failure.

## Dependencies
Compiler-flag dependencies: -std=c99. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-13.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 99 source lines, 1203 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), VLA semantic coverage.
