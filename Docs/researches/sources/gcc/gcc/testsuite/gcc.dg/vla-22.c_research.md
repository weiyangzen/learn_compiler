# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-22.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-22.c`. DejaGnu treats it as compile. Scenario-shaping options include -O2. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is bar, foo, baz.

## Important APIs/data structures
- Functions declared or defined: bar, foo, baz.
- `extern` contracts: bar.
- Struct types: S.
- GCC attributes used as part of the contract: always_inline.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are bar, foo, baz. Statement-level control flow is intentionally shallow. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -O2. Attribute parsing and propagation matter via always_inline. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-22.c` is consumed as one standalone testsuite translation unit..

## Risks
VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 22 source lines, 258 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, VLA semantic coverage.
