# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-cmp-short.h

## Purpose
This file is a GCC testsuite header fixture named `fold-vec-cmp-short.h` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. It is not executed standalone; sibling test sources include it and supply the final harness expectations. It is a shared AltiVec comparison helper that stamps out the callable surface for sibling Power8/Power9 code-generation checks. The visible callable surface is test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne. Scenario-shaping compiler options include -mvsx -O2, -mdejagnu-cpu=power8.

## Important APIs/data structures
- Function definitions in the file: test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne.
- Target-facing builtin or intrinsic entry points: vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne.

## Control flow
- The header contributes helper declarations, shared arrays, or reusable function bodies that are pulled into sibling tests rather than driven directly by DejaGnu.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Named function entry points participating directly in this flow are test3_eq, test6_eq, test3_ge, test6_ge, test3_gt, test6_gt, test3_le, test6_le, test3_lt, test6_lt, test3_ne, test6_ne.

## Dependencies
- This helper header has no standalone `dg-do` contract; target gating is inherited from includers, while local assumptions resolve to effective-target requirements such as powerpc_vsx.
- In-source compiler-option dependencies: -mvsx -O2, -mdejagnu-cpu=power8.
- Source-level include dependencies: <altivec.h>.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Source calls to vec_cmpeq, vec_cmpge, vec_cmpgt, vec_cmple, vec_cmplt, vec_cmpne bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Folded-vector cases rely on overloaded AltiVec headers plus target-specific pattern matching, so they simultaneously test the user-facing vector API and the backend mnemonic that should implement it.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- As a shared header fixture, one edit can fan out into several sibling failures, while the header itself provides no standalone signal until another file includes it.
- Vector tests are optimizer-sensitive: semantically equivalent loop rewrites or instruction substitutions may invalidate regex expectations without indicating a real user-visible regression.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- In-source build options: -mvsx -O2, -mdejagnu-cpu=power8.
- Effective-target gating: powerpc_vsx.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
