# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/e500-unord-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `e500-unord-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-eabi*` case, and the embedded directives define what counts as success. It targets e500 floating-point compare expansion, especially ordered or unordered helper generation, so the test watches final RTL for unwanted libcall paths. The visible callable surface is isgreater, isgreaterequal, isless, islessequal. Scenario-shaping compiler options include -O -fno-trapping-math -fdump-rtl-final.

## Important APIs/data structures
- Function definitions in the file: isgreater, isgreaterequal, isless, islessequal.
- Target-facing builtin or intrinsic entry points: __builtin_isgreater, __builtin_isgreaterequal, __builtin_isless, __builtin_islessequal.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 4 `return` site(s).
- Final validation is partly deferred to testsuite scans such as __unordsf2, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Dump-based checks inspect compiler phases named final after compilation to verify vectorizer, RTL, or final scheduling decisions.
- Named function entry points participating directly in this flow are isgreater, isgreaterequal, isless, islessequal.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-eabi*` with effective-target requirements none.
- In-source compiler-option dependencies: -O -fno-trapping-math -fdump-rtl-final.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially __unordsf2, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_isgreater, __builtin_isgreaterequal, __builtin_isless, __builtin_islessequal bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit __unordsf2 while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-eabi*`.
- In-source build options: -O -fno-trapping-math -fdump-rtl-final.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump-not "__unordsf2" "final" } } */.
- Dump-file expectations touch compiler phases named final.
