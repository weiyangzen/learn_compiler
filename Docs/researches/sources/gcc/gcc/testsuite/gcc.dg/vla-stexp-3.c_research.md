# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-stexp-3.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-stexp-3.c`. Top-of-file intent notes include PR91038. DejaGnu treats it as compile. It focuses on VLAs inside statement expressions, where evaluation order, scope, and `sizeof` semantics must survive lowering intact. The visible callable surface is bar.

## Important APIs/data structures
- Functions declared or defined: bar.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are bar. Statement-level control flow is intentionally shallow. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-stexp-3.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 11 source lines, 192 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), VLA semantic coverage.
