# Research: sources/gcc/gcc/testsuite/gcc.dg/Wunused-var-6.c

## Purpose
- This translation unit is a DejaGnu-driven GCC testsuite case focused on `Wunused-var` behavior.
- It exercises the warning/analysis path through `foo`, using compact code patterns whose only job is to trigger or suppress compiler diagnostics.
- The expected result is encoded inline with `dg-*` markers such as `set but not used`.

## Important APIs/Data Structures
- Functions under test: `foo`.
- Declared types/macros/attributes: `struct S { int a, b, c; };`; `typedef _Atomic struct S T;`; `static T x = (struct S) { 0, 0, 0 };	/* { dg-bogus "set but not used" } */`; `bar (0, x = (struct S) { 1, 1, 1 });`.

## Control Flow
- The test is intentionally small and mostly linear, but it still covers: straight-line call sequences.
- Execution paths are annotated inline so the compiler must attach warnings, errors, bogus-warning suppressions, or follow-up notes to specific statements rather than to the file generically.

## Dependencies
- No local includes are required; most semantics come from builtins, forward declarations, attributes, or implicit libc/GCC knowledge modeled by the compiler.
- Compiler option dependencies: `dg-options "-std=c11 -Wunused-but-set-variable" `.

## Integration Points
- The main integration point is GCC testsuite execution for `Wunused-var`, with DejaGnu comparing actual diagnostics against inline expectations during compile-only or target-gated runs.

## Risks
- The test is brittle in the usual GCC-testsuite way: small wording shifts, note placement changes, or altered range formatting can fail the case even when the underlying warning is still conceptually correct.
- `dg-bogus` checks make false positives the primary risk surface, so optimizer/path changes that start emitting extra notes can break the file without changing the nominal warning under test.

## Test/Build Signals
- Primary mode: `dg-do compile `.
- Build flags captured in-source: `dg-options "-std=c11 -Wunused-but-set-variable" `.
- Directive counts: `dg-bogus` x1, `dg-do` x1, `dg-options` x1.
- Representative expected diagnostics: `set but not used`.
- Source size signal: 14 lines, 1 detected function-like definitions, 1 explicitly annotated diagnostic sites.
