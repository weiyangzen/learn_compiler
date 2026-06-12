# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/doloop-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `doloop-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It checks hardware loop or counted-loop formation on PowerPC, keeping source control flow simple so backend loop recognition is the main variable. The visible callable surface is foo1, foo2. Scenario-shaping compiler options include -O2 -fno-unroll-loops.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `for` loop(s), 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as (?n)\maddi .*,.*,-1$, bdnz, mtctr, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are foo1, foo2.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -fno-unroll-loops.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially (?n)\maddi .*,.*,-1$, bdnz, mtctr, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit (?n)\maddi .*,.*,-1$, bdnz, mtctr while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -fno-unroll-loops.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not {(?n)\maddi .*,.*,-1$} } } */, /* { dg-final { scan-assembler-times "bdnz" 2 } } */, /* { dg-final { scan-assembler-times "mtctr" 2 } } */.
