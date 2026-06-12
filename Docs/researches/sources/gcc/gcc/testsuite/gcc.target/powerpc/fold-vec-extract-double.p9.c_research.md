# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-extract-double.p9.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fold-vec-extract-double.p9.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target p9vector_hw` case, and the embedded directives define what counts as success. It is part of the PowerPC folded-vector builtin coverage: the source is intentionally small so one AltiVec/VSX builtin family maps cleanly onto a predictable opcode pattern. The visible callable surface is testd_var, testd_cst. Scenario-shaping compiler options include -mdejagnu-cpu=power9 -O2 .

## Important APIs/data structures
- Function definitions in the file: testd_var, testd_cst.
- Target-facing builtin or intrinsic entry points: vec_extract.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mxxlor\M, \mrldic\M, \mmtvsrdd\M, \mvslo\M, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are testd_var, testd_cst.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target p9vector_hw` with effective-target requirements p9vector_hw.
- In-source compiler-option dependencies: -mdejagnu-cpu=power9 -O2 .
- Source-level include dependencies: <altivec.h>.
- Local macro definitions that shape the testcase: LEFTMOST_ELEMENT_INDEX.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mxxlor\M, \mrldic\M, \mmtvsrdd\M, \mvslo\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to vec_extract bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mxxlor\M, \mrldic\M, \mmtvsrdd\M, \mvslo\M while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- Primary harness mode: `dg-do compile target p9vector_hw`.
- In-source build options: -mdejagnu-cpu=power9 -O2 .
- Effective-target gating: p9vector_hw.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\mxxlor\M} 2 { target lp64} } } */, /* { dg-final { scan-assembler-times {\mrldic\M} 1 { target lp64} } } */, /* { dg-final { scan-assembler-times {\mmtvsrdd\M} 1 { target lp64} } } */, /* { dg-final { scan-assembler-times {\mvslo\M} 1 { target lp64} } } */.
