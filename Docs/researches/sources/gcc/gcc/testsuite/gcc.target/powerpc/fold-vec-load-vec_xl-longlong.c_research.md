# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-load-vec_xl-longlong.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fold-vec-load-vec_xl-longlong.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It is part of the PowerPC folded-vector builtin coverage: the source is intentionally small so one AltiVec/VSX builtin family maps cleanly onto a predictable opcode pattern. The visible callable surface is vec_xl. Scenario-shaping compiler options include -mvsx -O2.

## Important APIs/data structures
- Callable declarations or prototypes visible in source: vec_xl.
- Preprocessor-generated API surface: BUILD_VAR_TEST(test1, vector long long, signed long long, long long), BUILD_VAR_TEST(test2, vector long long, signed int, long long), BUILD_VAR_TEST(test4, vector long long, signed long long, vector long long), BUILD_VAR_TEST(test5, vector long long, signed int, vector long long), BUILD_VAR_TEST(test7, vector unsigned long long, signed long long, unsigned long long), BUILD_VAR_TEST(test8, vector unsigned long long, signed int, unsigned long long), BUILD_VAR_TEST(test10, vector unsigned long long, signed long long, vector unsigned long long), BUILD_VAR_TEST(test11, vector unsigned long long, signed int, vector unsigned long long), BUILD_CST_TEST(test3, vector long long, 12, long long), BUILD_CST_TEST(test6, vector long long, 12, vector long long), and 2 more.
- Target-facing builtin or intrinsic entry points: vec_xl.

## Control flow
- Much of the effective control flow is stamped out by macro expansion so one template can cover many offset, type, or builtin combinations with identical structure.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mlxvd2x\M|\mlxvx\M|\mlvx\M|\mplxv\M, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are vec_xl.

## Dependencies
- DejaGnu action and target gating come from `dg-do none` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mvsx -O2.
- Source-level include dependencies: <altivec.h>.
- Local macro definitions that shape the testcase: BUILD_VAR_TEST, BUILD_CST_TEST.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mlxvd2x\M|\mlxvx\M|\mlvx\M|\mplxv\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to vec_xl bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mlxvd2x\M|\mlxvx\M|\mlvx\M|\mplxv\M while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mvsx -O2.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\mlxvd2x\M|\mlxvx\M|\mlvx\M|\mplxv\M} 12 } } */.
