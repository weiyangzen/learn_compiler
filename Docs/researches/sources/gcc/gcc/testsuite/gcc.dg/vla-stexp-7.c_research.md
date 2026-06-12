# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-stexp-7.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-stexp-7.c`. Top-of-file intent notes include PR91038. DejaGnu treats it as run. Scenario-shaping options include -O2 -Wunused-variable. It focuses on VLAs inside statement expressions, where evaluation order, scope, and `sizeof` semantics must survive lowering intact. The visible callable surface is zouhe_left, main.

## Important APIs/data structures
- Functions declared or defined: zouhe_left, main.
- Macro constants or helpers: ARRAY_SIZE.
- Struct types: lbm.
- GCC builtins referenced directly: __builtin_abort.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are zouhe_left, main. Visible statement structure includes 4 `if`, 1 `return`. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation. Wrong-code or semantic mismatches terminate through `abort`-style calls, turning a subtle compiler issue into a hard test failure.

## Dependencies
Compiler-flag dependencies: -O2 -Wunused-variable. Builtin semantics matter for __builtin_abort. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-stexp-7.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 44 source lines, 814 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), builtin coverage, VLA semantic coverage.
