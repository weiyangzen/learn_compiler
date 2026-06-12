# Research: sources/gcc/gcc/testsuite/gcc.dg/union-cast-2.c

## Purpose
This file contributes `gcc.dg` coverage for union layout, access, and extension behavior. It is a union cast extension regression testcase where `union-cast-2.c` preserves a compact reproducer for one GCC front-end, warning, code-generation, or vectorization contract. The leading comment ties the case to `PR 23155 We should get two error messages, one about union cast and the other about array access for non lvalues.`. DejaGnu drives it as compile. The inline option contract enables -std=c89 -pedantic-errors.

## Important APIs/data structures
- Callable surface: foo5.
- Union types: vx.
- File-scope objects or declaration anchors: vec.
- The important data structures are the union members and surrounding structs that stress layout rules, aliasing, return-value handling, or GNU union-cast extensions.

## Control flow
Execution-relevant entrypoints in the file are foo5. Statement-level control flow is intentionally shallow. Control flow is usually minimal because the case relies more on data representation and assignment/return semantics than on deep branching.

## Dependencies
Compiler flag dependencies: -std=c89 -pedantic-errors. The file depends primarily on the DejaGnu `gcc.dg` harness and the specific GCC pass, warning engine, or target backend behavior named by its directives and source pattern.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-error` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/union-cast-2.c` integrates as a standard `gcc.dg` testcase whose outcome is determined by compile/assemble/run success, expected diagnostics, and any `dg-final` dump or assembler scans.

## Risks
The testcase is sensitive to exact diagnostic presence or wording, so front-end message churn can break it without changing the underlying semantic rule. Union tests are exposed to ABI, layout, and extension-rule changes, especially when the reduced case depends on how back ends return or store union values.

## Test/build signals
Build/test signal summary: 15 source lines, 370 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s), 1 function-like entrypoint(s), directive-driven `gcc.dg` regression coverage.
