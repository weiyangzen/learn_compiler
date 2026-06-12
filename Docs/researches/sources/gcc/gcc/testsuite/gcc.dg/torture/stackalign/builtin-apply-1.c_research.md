# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-1.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `builtin-apply-1.c`. It relies on the default `gcc.dg/torture` harness behavior and any inline `dg-*` directives present in the source. Top-of-file notes capture intent such as PR 11184, Origin: Dara Hazeghi <dhazeghi@yahoo.com>. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are objc_msg_sendv.

## Important APIs/data structures
- Functions declared or defined in the file: objc_msg_sendv.
- GCC builtins referenced directly: __builtin_apply.

## Control flow
Execution pressure flows through objc_msg_sendv. Visible statement structure includes 1 `return`.

## Dependencies
Builtin semantics matter for __builtin_apply. Target capability gating requires untyped_assembly. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 10 source lines, 228 bytes, 1 `dg-require-effective-target` marker(s), builtin coverage, ABI stack-alignment coverage.
