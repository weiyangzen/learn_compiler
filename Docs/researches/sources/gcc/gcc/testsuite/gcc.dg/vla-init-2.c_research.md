# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-init-2.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-init-2.c`. Top-of-file intent notes include Arrays of unknown size with element type a VLA type should not be initialized (C99 isn't clear about whether such arrays are VLAs, but this is the only reasonable interpretation). Bug 16409, first testcase.. DejaGnu treats it as compile. It focuses on invalid initialization of variable-length arrays, so the expected behavior is a front-end diagnostic rather than optimized code generation. The visible callable surface is foo.

## Important APIs/data structures
- Functions declared or defined: foo.
- File-scope objects or declaration anchors: i.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are foo. Statement-level control flow is intentionally shallow. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-error` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-init-2.c` is consumed as one standalone testsuite translation unit..

## Risks
The contract depends on exact diagnostic behavior, so wording or location changes can fail the test even if semantics are unchanged. VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 9 source lines, 391 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s), VLA semantic coverage.
