# Research: sources/gcc/gcc/testsuite/gcc.dg/Wzero-length-array-bounds-2-novec.c

## Purpose
- This translation unit is a DejaGnu-driven GCC testsuite case focused on `Wzero-length-array-bounds` behavior.
- It exercises the warning/analysis path through `test_C_global_buf`, using compact code patterns whose only job is to trigger or suppress compiler diagnostics.
- The expected result is encoded inline with `dg-*` markers such as `\\\[-Warray-bounds` and `\\\[-Wzero-length-bounds`.

## Important APIs/Data Structures
- Functions under test: `test_C_global_buf`.
- Declared types/macros/attributes: `struct A { int i; };`; `struct B { int j; struct A a[0]; };`; `struct C`; `struct B b1;`; `struct B b2;`; `char cbuf1[1 * sizeof (struct C)];`.

## Control Flow
- The test is intentionally small and mostly linear, but it still covers: straight-line call sequences.
- Execution paths are annotated inline so the compiler must attach warnings, errors, bogus-warning suppressions, or follow-up notes to specific statements rather than to the file generically.

## Dependencies
- No local includes are required; most semantics come from builtins, forward declarations, attributes, or implicit libc/GCC knowledge modeled by the compiler.
- Compiler option dependencies: `dg-options "-O2 -Wall -fno-tree-vectorize" `.

## Integration Points
- The main integration point is GCC testsuite execution for `Wzero-length-array-bounds`, with DejaGnu comparing actual diagnostics against inline expectations during compile-only or target-gated runs.

## Risks
- The test is brittle in the usual GCC-testsuite way: small wording shifts, note placement changes, or altered range formatting can fail the case even when the underlying warning is still conceptually correct.

## Test/Build Signals
- Primary mode: `dg-do compile `.
- Build flags captured in-source: `dg-options "-O2 -Wall -fno-tree-vectorize" `.
- Directive counts: `dg-do` x1, `dg-options` x1, `dg-warning` x10.
- Representative expected diagnostics: `\\\[-Warray-bounds`, `\\\[-Wzero-length-bounds`.
- Source size signal: 45 lines, 1 detected function-like definitions, 10 explicitly annotated diagnostic sites.
