# Research: sources/gcc/gcc/testsuite/gcc.dg/union-4.c

## Purpose
This file contributes `gcc.dg` coverage for union layout, access, and extension behavior. It is a union semantics regression testcase where `union-4.c` preserves a compact reproducer for one GCC front-end, warning, code-generation, or vectorization contract. DejaGnu drives it as compile. The inline option contract enables -O -fdump-rtl-cse1. Success is partly anchored to dump or assembly observations such as cse1.

## Important APIs/data structures
- Callable surface: foo, abort.
- Typedef names: uint32, uint64.
- File-scope objects or declaration anchors: uint32, uint64.
- The important data structures are the union members and surrounding structs that stress layout rules, aliasing, return-value handling, or GNU union-cast extensions.

## Control flow
Execution-relevant entrypoints in the file are foo, abort. Visible control constructs include 1 `if`. Control flow is usually minimal because the case relies more on data representation and assignment/return semantics than on deep branching.

## Dependencies
Compiler flag dependencies: -O -fdump-rtl-cse1. The file depends primarily on the DejaGnu `gcc.dg` harness and the specific GCC pass, warning engine, or target backend behavior named by its directives and source pattern.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-final` appears 1 time(s). Dump-stage or codegen integration points include cse1. The path `sources/gcc/gcc/testsuite/gcc.dg/union-4.c` integrates as a standard `gcc.dg` testcase whose outcome is determined by compile/assemble/run success, expected diagnostics, and any `dg-final` dump or assembler scans.

## Risks
Union tests are exposed to ABI, layout, and extension-rule changes, especially when the reduced case depends on how back ends return or store union values.

## Test/build signals
Build/test signal summary: 22 source lines, 380 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 2 function-like entrypoint(s), dump/codegen coverage for cse1, directive-driven `gcc.dg` regression coverage.
