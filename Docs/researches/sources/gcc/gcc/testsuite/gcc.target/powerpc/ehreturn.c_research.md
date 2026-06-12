# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ehreturn.c

## Purpose
This file is a GCC testsuite compile-only testcase named `ehreturn.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It is a focused exception-return lowering regression whose value comes from the generated epilogue shape rather than from broad program behavior. The visible callable surface is foo. Scenario-shaping compiler options include -O2 -mminimal-toc -mno-multiple.

## Important APIs/data structures
- Function definitions in the file: foo.
- Target-facing builtin or intrinsic entry points: __builtin_unwind_init, __builtin_eh_return.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Final validation is partly deferred to testsuite scans such as (st\[wd\]|evstdd) 30,, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are foo.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -mminimal-toc -mno-multiple.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially (st\[wd\]|evstdd) 30,, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_unwind_init, __builtin_eh_return bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit (st\[wd\]|evstdd) 30, while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mminimal-toc -mno-multiple.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "(st\[wd\]|evstdd) 30," } } */.
