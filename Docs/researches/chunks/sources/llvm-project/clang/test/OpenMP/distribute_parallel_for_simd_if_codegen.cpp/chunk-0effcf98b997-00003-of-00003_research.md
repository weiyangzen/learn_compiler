## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_if_codegen.cpp`

This chunk is generated LLVM IR `FileCheck` coverage for Clang OpenMP codegen, focused on `distribute parallel for simd` with `if` behavior across target/offload and host fallback forms. It validates the exact lowering shape for template `tmain<int>`, `main`, and `gtid_test`.

Important symbols and runtime calls:
- `@__tgt_target_kernel` launches offloaded target regions and receives populated `__tgt_kernel_arguments`.
- `@__kmpc_fork_teams` enters OpenMP teams regions for offloaded kernels.
- `@__kmpc_for_static_init_4` / `@__kmpc_for_static_fini` implement static worksharing loop partitioning.
- `@__kmpc_fork_call` is expected for parallel execution.
- `@__kmpc_serialized_parallel` / `@__kmpc_end_serialized_parallel` are expected when an `if` condition disables parallelism.
- Outlined functions such as `__omp_offloading_...__Z5tmainIiEiT__l59(.omp_outlined...)` represent target and nested OpenMP region bodies.

The chunk checks several configurations:
- Offload kernel argument setup: base pointers, mapped pointers, mapper arrays, sizes, maptypes, trip count `100`, launch bounds/default fields.
- Offload failure fallback paths that call the host outlined function directly.
- Three target regions around source lines `l59`, `l65`, and `l71`.
- Conditional parallel behavior: `l59` uses `__kmpc_fork_call`; `l65` uses serialized parallel; `l71` branches on loaded `arg` and emits both paths.
- Host-only checks under `CHECK13` and `CHECK15`, including loop metadata/access groups and explicit `if` lowering in `main`.

Dependencies are LLVM/Clang test infrastructure, OpenMP runtime ABI names, target offload ABI structures, and `FileCheck` prefix stability. The tested source body references placeholder functions `fn1` through `fn6`, recursive `gtid_test`, global `Arg`, and template instantiation `_Z5tmainIiEiT_`.

Integration role: this is regression coverage for Clang’s OpenMP code generation contract. It guards both runtime call selection and IR structure, especially where `if` clauses decide between parallel fork and serialized execution.

Risks:
- Very brittle checks: small IR naming, attribute, metadata, or control-flow changes can require updates.
- ABI-sensitive fields in `__tgt_kernel_arguments` must stay aligned with runtime expectations.
- The offload fallback checks are important because a wrong outlined function signature or argument packing can compile but fail at runtime.
- Loop metadata/access-group checks imply vectorization/simd semantics are part of the regression surface.

Study notes:
- Read this as expected IR, not executable logic.
- The key distinction is `__kmpc_fork_call` versus serialized parallel calls.
- `CHECK13` appears to cover a non-conditional or always-parallel shape, while `CHECK15` explicitly checks captured `Arg` and two loop bodies for true/false `if` paths.
- The repeated `0..99` loop lowering confirms canonical OpenMP loop normalization and final `i = 100` handling.
