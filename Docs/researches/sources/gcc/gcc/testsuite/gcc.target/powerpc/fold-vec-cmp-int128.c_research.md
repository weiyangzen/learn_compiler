# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-cmp-int128.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fold-vec-cmp-int128.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It is part of the PowerPC folded-vector builtin coverage: the source is intentionally small so one AltiVec/VSX builtin family maps cleanly onto a predictable opcode pattern. The visible callable surface is test_eq, testu_eq, test_ge, testu_ge, test_gt, testu_gt, test_le, testu_le, test_lt, testu_lt, test_ne, testu_ne. Scenario-shaping compiler options include -mdejagnu-cpu=power10 -O2.

## Important APIs/data structures
- Function definitions in the file: test_eq, testu_eq, test_ge, testu_ge, test_gt, testu_gt, test_le, testu_le, test_lt, testu_lt, test_ne, testu_ne.
- Target-facing builtin or intrinsic entry points: vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Final validation is partly deferred to testsuite scans such as vcmpequq, vcmpgtsq, vcmpgtuq, xxlnor, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are test_eq, testu_eq, test_ge, testu_ge, test_gt, testu_gt, test_le, testu_le, test_lt, testu_lt, test_ne, testu_ne.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements power10_ok, int128.
- In-source compiler-option dependencies: -mdejagnu-cpu=power10 -O2.
- Source-level include dependencies: <altivec.h>.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vcmpequq, vcmpgtsq, vcmpgtuq, xxlnor, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit vcmpequq, vcmpgtsq, vcmpgtuq, xxlnor while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mdejagnu-cpu=power10 -O2.
- Effective-target gating: power10_ok, int128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vcmpequq" 4 } } */, /* { dg-final { scan-assembler-times "vcmpgtsq" 4 } } */, /* { dg-final { scan-assembler-times "vcmpgtuq" 4 } } */, /* { dg-final { scan-assembler-times "xxlnor" 6 } } */.
