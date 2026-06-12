# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-cmp-longlong.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fold-vec-cmp-longlong.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It is part of the PowerPC folded-vector builtin coverage: the source is intentionally small so one AltiVec/VSX builtin family maps cleanly onto a predictable opcode pattern. The visible callable surface is test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne. Scenario-shaping compiler options include -mvsx -O2, -mdejagnu-cpu=power8.

## Important APIs/data structures
- Function definitions in the file: test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne.
- Target-facing builtin or intrinsic entry points: vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Final validation is partly deferred to testsuite scans such as vcmpequd, vcmpgtsd, vcmpgtud, xxlnor, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mvsx -O2, -mdejagnu-cpu=power8.
- Source-level include dependencies: <altivec.h>.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vcmpequd, vcmpgtsd, vcmpgtud, xxlnor, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit vcmpequd, vcmpgtsd, vcmpgtud, xxlnor while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mvsx -O2, -mdejagnu-cpu=power8.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vcmpequd" 4 } } */, /* { dg-final { scan-assembler-times "vcmpgtsd" 4 } } */, /* { dg-final { scan-assembler-times "vcmpgtud" 4 } } */, /* { dg-final { scan-assembler-times "xxlnor" 6 } } */.
