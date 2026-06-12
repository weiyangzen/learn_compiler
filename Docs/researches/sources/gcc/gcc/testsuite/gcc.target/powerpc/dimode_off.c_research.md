# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dimode_off.c

## Purpose
This file is a GCC testsuite assembler-shape testcase named `dimode_off.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `assemble` case, and the embedded directives define what counts as success. It stresses boundary offsets for `DImode` loads and stores, using many near-limit addressing expressions and object-size expectations to catch code-size or addressing-regression issues. The visible callable surface is w1, w2, w3, w4, w5, w6, w7, w8, w9, w10, w11, w12, and 28 more. Scenario-shaping compiler options include -O2 -fno-align-functions -fno-asynchronous-unwind-tables -mtraceback=no -mno-prefixed -save-temps.

## Important APIs/data structures
- Function definitions in the file: w1, w2, w3, w4, w5, w6, w7, w8, w9, w10, w11, w12, w13, w14, w15, w16, and 24 more.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 20 `return` site(s).
- Final validation is partly deferred to testsuite scans such as (st|l)fd, text == 440 { target { lp64, text <= 640 { target { ilp32, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are w1, w2, w3, w4, w5, w6, w7, w8, w9, w10, w11, w12, and 28 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do assemble` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -fno-align-functions -fno-asynchronous-unwind-tables -mtraceback=no -mno-prefixed -save-temps.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially (st|l)fd, text == 440 { target { lp64, text <= 640 { target { ilp32, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit (st|l)fd, text == 440 { target { lp64, text <= 640 { target { ilp32 while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- The object-size check constrains code shape tightly, so harmless scheduling or prologue differences can require coordinated expected-size updates.

## Test/build signals
- Primary harness mode: `dg-do assemble`.
- In-source build options: -O2 -fno-align-functions -fno-asynchronous-unwind-tables -mtraceback=no -mno-prefixed -save-temps.
- Final scan directives recorded in comments: /* { dg-final { object-size text == 440 { target { lp64 } } } } */, /* { dg-final { object-size text <= 640 { target { ilp32 } } } } */, /* { dg-final { scan-assembler-not "(st|l)fd" } } */.
