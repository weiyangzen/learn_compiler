# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-extract-longlong.p8.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fold-vec-extract-longlong.p8.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It is part of the PowerPC folded-vector builtin coverage: the source is intentionally small so one AltiVec/VSX builtin family maps cleanly onto a predictable opcode pattern. The visible callable surface is testbl_var, testsl_var, testul_var, testbl_cst, testsl_cst, testul_cst. Scenario-shaping compiler options include -mdejagnu-cpu=power8 -mvsx -O2.

## Important APIs/data structures
- Function definitions in the file: testbl_var, testsl_var, testul_var, testbl_cst, testsl_cst, testul_cst.
- Target-facing builtin or intrinsic entry points: vec_extract.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 6 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mxori\M, \mrldic\M|\mrlwinm\M, \mstxvd2x\M|\mstxvw4x\M, \madd\M, \mlwz\M, \mmfvsrd\M, and 3 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are testbl_var, testsl_var, testul_var, testbl_cst, testsl_cst, testul_cst.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power8 -mvsx -O2.
- Source-level include dependencies: <altivec.h>.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mxori\M, \mrldic\M|\mrlwinm\M, \mstxvd2x\M|\mstxvw4x\M, \madd\M, \mlwz\M, \mmfvsrd\M, \mmtvsrd\M, \mxxpermdi\M, and 1 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to vec_extract bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mxori\M, \mrldic\M|\mrlwinm\M, \mstxvd2x\M|\mstxvw4x\M, \madd\M, and 5 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mdejagnu-cpu=power8 -mvsx -O2.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\mxori\M} 3 { target le } } } */, /* { dg-final { scan-assembler-times {\mrldic\M|\mrlwinm\M} 3 } } */, /* { dg-final { scan-assembler-times {\mstxvd2x\M|\mstxvw4x\M} 4 { target ilp32 } } } */, /* { dg-final { scan-assembler-times {\madd\M} 3 { target ilp32 } } } */, /* { dg-final { scan-assembler-times {\mlwz\M} 11 { target ilp32 } } } */, /* { dg-final { scan-assembler-times {\mmfvsrd\M} 6 { target lp64 } } } */, and 5 more.
