## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp`

This chunk is the tail of a Clang OpenMP codegen test. It consists entirely of `FileCheck` expectations for emitted LLVM IR, focused on `parallel master taskloop simd` lowering and SIMD loop metadata under one or more target/check configurations.

Important visible symbols and checked IR:

- `@main(i32, ptr)` is checked under `CHECK8`.
- `@__cxx_global_var_init`, `_GLOBAL__sub_I_parallel_master_taskloop_simd_codegen.cpp`, `_ZN1SC1Ei`, and `_ZN1SC2Ei` verify static initialization and C++ constructor lowering for a visible `S` object.
- OpenMP/SIMD control flow is asserted through labels such as `omp.inner.for.cond`, `omp.inner.for.body`, `omp.inner.for.inc`, `omp.inner.for.end`, `simd.if.then`, `simd.if.end`, and `omp_if.then/else/end`.
- Loop induction variables are explicitly checked as `i32` or `i64` allocas such as `.omp.iv`, `.omp.lb`, and `.omp.ub`.
- SIMD access grouping is validated with `!llvm.access.group [[ACC_GRP...]]` and loop metadata such as `!llvm.loop [[LOOP...]]`.
- Alignment/non-null metadata is checked on local pointer reloads using `!nonnull` and `!align`.

Dependencies and test integration:

- This is not runtime code; it is LLVM IR pattern validation for Clang’s OpenMP code generator.
- It depends on LLVM `FileCheck` syntax and Clang’s stable-enough IR emission for the selected OpenMP constructs.
- The check prefixes `CHECK7` and `CHECK8` indicate multiple RUN configurations earlier in the file, likely differing by target, OpenMP mode, optimization, or architecture. Only the expectations are visible here.

Behavior under test:

- Canonical loop lowering for simple `for` loops with bounds `0..9`.
- SIMD loop metadata attachment on vectorizable OpenMP regions.
- Conditional SIMD execution via `simd.if.then` / `simd.if.end`.
- OpenMP `if` clause lowering into `omp_if.then` and `omp_if.else`, with access-group metadata only on the SIMD-enabled path.
- Collapsed/nested loop index reconstruction using division/modulo-style arithmetic over a flattened `i64` induction variable.
- Constructor codegen for `S::S(int)`, including loop initialization and final assignment into a struct field.

Risks and maintenance notes:

- These checks are very sensitive to IR naming, basic block structure, arithmetic canonicalization, metadata placement, and target data layout.
- Small frontend or LLVM optimizer/codegen changes can break this test even if semantics remain correct.
- The repeated arithmetic checks around flattened loop indices are especially brittle.
- Metadata checks are important: losing `!llvm.access.group` or loop metadata would weaken SIMD/vectorization guarantees.
- Because this is a partial chunk, source pragmas, RUN lines, target triples, and the original C++ statements are not visible; avoid drawing conclusions about exact OpenMP clauses beyond what the checked IR proves.
