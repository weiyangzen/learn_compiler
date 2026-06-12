# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/direct-move-float3.c

## Purpose
This file is a GCC testsuite compile-only testcase named `direct-move-float3.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target lp64` case, and the embedded directives define what counts as success. It checks register-to-register and memory-to-register moves across GPR, FPR, AltiVec, and VSX classes, with pass/fail driven by both functional copying and the absence or presence of direct-move opcodes. The visible callable surface is ui_d. Scenario-shaping compiler options include -mvsx -O2, -mdejagnu-cpu=power8.

## Important APIs/data structures
- Function definitions in the file: ui_d.
- User-defined data structures and aliases: unions u.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mmfvsrwz\M, \mxscvdpsp\M, \mmfvsrd\M, \mmtvsrwz\M, \mmtvsrd\M, \mxscvdpspn\M, and 1 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are ui_d.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target lp64` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mvsx -O2, -mdejagnu-cpu=power8.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mmfvsrwz\M, \mxscvdpsp\M, \mmfvsrd\M, \mmtvsrwz\M, \mmtvsrd\M, \mxscvdpspn\M, \msrdi\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Direct-move tests also integrate inline assembly constraints with GCC register allocation, because the artificial `asm` operands force values through particular register classes before the copy is validated.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mmfvsrwz\M, \mxscvdpsp\M, \mmfvsrd\M, \mmtvsrwz\M, and 3 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target lp64`.
- In-source build options: -mvsx -O2, -mdejagnu-cpu=power8.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mmfvsrwz\M} } } */, /* { dg-final { scan-assembler {\mxscvdpsp\M} } } */, /* { dg-final { scan-assembler-not {\mmfvsrd\M} } } */, /* { dg-final { scan-assembler-not {\mmtvsrwz\M} } } */, /* { dg-final { scan-assembler-not {\mmtvsrd\M} } } */, /* { dg-final { scan-assembler-not {\mxscvdpspn\M} } } */, and 1 more.
