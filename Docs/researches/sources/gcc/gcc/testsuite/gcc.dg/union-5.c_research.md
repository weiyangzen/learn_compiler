# Research: sources/gcc/gcc/testsuite/gcc.dg/union-5.c

## Purpose
This file contributes `gcc.dg` coverage for union layout, access, and extension behavior. It is a union semantics regression testcase where `union-5.c` preserves a compact reproducer for one GCC front-end, warning, code-generation, or vectorization contract. DejaGnu drives it as run. The inline option contract enables -O -fgcse -fno-split-wide-types.

## Important APIs/data structures
- Callable surface: foo, main, abort.
- Typedef names: uint16_t, uint32_t, uint64_t.
- File-scope objects or declaration anchors: uint16_t, uint32_t, uint64_t.
- Attribute spellings: noinline.
- The important data structures are the union members and surrounding structs that stress layout rules, aliasing, return-value handling, or GNU union-cast extensions.

## Control flow
Execution-relevant entrypoints in the file are foo, main, abort. Visible control constructs include 2 `if`, 1 `return`. Control flow is usually minimal because the case relies more on data representation and assignment/return semantics than on deep branching.

## Dependencies
Attribute syntax dependencies: noinline. Compiler flag dependencies: -O -fgcse -fno-split-wide-types. The file depends primarily on the DejaGnu `gcc.dg` harness and the specific GCC pass, warning engine, or target backend behavior named by its directives and source pattern.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/union-5.c` integrates as a standard `gcc.dg` testcase whose outcome is determined by compile/assemble/run success, expected diagnostics, and any `dg-final` dump or assembler scans.

## Risks
Union tests are exposed to ABI, layout, and extension-rule changes, especially when the reduced case depends on how back ends return or store union values.

## Test/build signals
Build/test signal summary: 46 source lines, 629 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 3 function-like entrypoint(s), attribute coverage, directive-driven `gcc.dg` regression coverage.
