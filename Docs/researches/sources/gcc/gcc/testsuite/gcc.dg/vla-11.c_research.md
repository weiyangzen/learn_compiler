# Research: sources/gcc/gcc/testsuite/gcc.dg/vla-11.c

## Purpose
This file is a GCC variable-length-array regression testcase under `gcc.dg` for `vla-11.c`. Top-of-file intent notes include Further tests of [*] being rejected other that in declarations, as per the consensus in DR#341 that the second example there should be invalid (but warnings because the final wording appears to allow these cases)., Origin: Joseph Myers <joseph@codesourcery.com>. DejaGnu treats it as compile. Scenario-shaping options include -std=c99 -pedantic-errors. It focuses on variably modified array semantics across parsing, gimplification, optimization, or debug info, depending on the inline directives. The visible callable surface is foo11a, foo11b, foo11c.

## Important APIs/data structures
- Functions declared or defined: foo11a, foo11b, foo11c.
- Struct types: s.
- The important data structures are variably modified array types, their bound expressions, and any side-effect counters used to prove evaluation order.

## Control flow
Execution-relevant entrypoints are foo11a, foo11b, foo11c. Statement-level control flow is intentionally shallow. The control-flow contract is often about when a bound expression executes, whether `sizeof` triggers evaluation, or whether invalid syntax is rejected before code generation.

## Dependencies
Compiler-flag dependencies: -std=c99 -pedantic-errors. These tests depend on front-end VLA semantics and, in run cases, on preserving those semantics through gimplification and optimization.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-warning` appears 3 time(s). `dg-error` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/vla-11.c` is consumed as one standalone testsuite translation unit..

## Risks
The contract depends on exact diagnostic behavior, so wording or location changes can fail the test even if semantics are unchanged. VLA tests are exposed to subtle evaluation-order, scope-lifetime, and extension-vs-standard interpretation changes.

## Test/build signals
Build/test signal summary: 12 source lines, 810 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 3 `dg-warning` marker(s), 1 `dg-error` marker(s), VLA semantic coverage.
