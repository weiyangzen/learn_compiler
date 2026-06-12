# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/direct-move-float1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `direct-move-float1.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target lp64` case, and the embedded directives define what counts as success. It checks register-to-register and memory-to-register moves across GPR, FPR, AltiVec, and VSX classes, with pass/fail driven by both functional copying and the absence or presence of direct-move opcodes. Scenario-shaping compiler options include -mdejagnu-cpu=power8 -mvsx -O2.

## Important APIs/data structures
- The file intentionally exposes very little API surface; its contract is mostly the declaration syntax and embedded DejaGnu directives.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Final validation is partly deferred to testsuite scans such as \mmtvsrd\M, \mmfvsrwz\M, \mxscvdpspn\M, \mxscvspdpn\M, so the last stage of control flow happens in DejaGnu rather than inside the testcase.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target lp64` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power8 -mvsx -O2.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.
- Source-level include dependencies: "direct-move.h".
- Local macro definitions that shape the testcase: TYPE, IS_FLOAT, NO_ALTIVEC.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mmtvsrd\M, \mmfvsrwz\M, \mxscvdpspn\M, \mxscvspdpn\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Direct-move tests also integrate inline assembly constraints with GCC register allocation, because the artificial `asm` operands force values through particular register classes before the copy is validated.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mmtvsrd\M, \mmfvsrwz\M, \mxscvdpspn\M, \mxscvspdpn\M while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target lp64`.
- In-source build options: -mdejagnu-cpu=power8 -mvsx -O2.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mmtvsrd\M} } } */, /* { dg-final { scan-assembler {\mmfvsrwz\M} } } */, /* { dg-final { scan-assembler {\mxscvdpspn\M} } } */, /* { dg-final { scan-assembler {\mxscvspdpn\M} } } */.
