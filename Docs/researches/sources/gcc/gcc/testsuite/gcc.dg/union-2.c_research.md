# Research: sources/gcc/gcc/testsuite/gcc.dg/union-2.c

## Purpose
This file contributes `gcc.dg` coverage for union layout, access, and extension behavior. It is a union semantics regression testcase where `union-2.c` preserves a compact reproducer for one GCC front-end, warning, code-generation, or vectorization contract. DejaGnu drives it as run.

## Important APIs/data structures
- Callable surface: foo, main, va_start, va_end.
- Union types: U.
- File-scope objects or declaration anchors: u.
- The important data structures are the union members and surrounding structs that stress layout rules, aliasing, return-value handling, or GNU union-cast extensions.

## Control flow
Execution-relevant entrypoints in the file are foo, main, va_start, va_end. Visible control constructs include 1 `return`. Control flow is usually minimal because the case relies more on data representation and assignment/return semantics than on deep branching.

## Dependencies
Direct includes: <stdarg.h>. The file depends primarily on the DejaGnu `gcc.dg` harness and the specific GCC pass, warning engine, or target backend behavior named by its directives and source pattern.

## Integration points
`dg-do` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/union-2.c` integrates as a standard `gcc.dg` testcase whose outcome is determined by compile/assemble/run success, expected diagnostics, and any `dg-final` dump or assembler scans.

## Risks
Union tests are exposed to ABI, layout, and extension-rule changes, especially when the reduced case depends on how back ends return or store union values.

## Test/build signals
Build/test signal summary: 28 source lines, 367 bytes, 1 `dg-do` marker(s), 1 direct include(s), 4 function-like entrypoint(s), directive-driven `gcc.dg` regression coverage.
