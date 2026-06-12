# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dform-3.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dform-3.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-* && lp64` case, and the embedded directives define what counts as success. It targets ISA 3.0 VSX D-form load/store generation, making sure modern D-form vector memory ops appear while older X-form or direct-move fallback sequences do not. The visible callable surface is add, gpr. Scenario-shaping compiler options include -mdejagnu-cpu=power9 -mvsx -O2.

## Important APIs/data structures
- Function definitions in the file: add, gpr.
- User-defined data structures and aliases: structs foo.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Final validation is partly deferred to testsuite scans such as lxv, stxv, lxvx, stxvx, mfvsrd, mfvsrld, and 2 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are add, gpr.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-* && lp64` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power9 -mvsx -O2.
- Local macro definitions that shape the testcase: TYPE.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially lxv, stxv, lxvx, stxvx, mfvsrd, mfvsrld, l\[dq\], st\[dq\], which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit lxv, stxv, lxvx, stxvx, and 4 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-* && lp64`.
- In-source build options: -mdejagnu-cpu=power9 -mvsx -O2.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "lxv " } } */, /* { dg-final { scan-assembler "stxv " } } */, /* { dg-final { scan-assembler-not "lxvx " } } */, /* { dg-final { scan-assembler-not "stxvx " } } */, /* { dg-final { scan-assembler-not "mfvsrd " } } */, /* { dg-final { scan-assembler-not "mfvsrld " } } */, and 2 more.
