## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_codegen.cpp`

This chunk is a large `FileCheck` expectation block for Clang OpenMP code generation, specifically `distribute parallel for simd` and related offload lowering. It validates emitted LLVM IR for multiple target/data-model variants (`CHECK3`, `CHECK5`, `CHECK7`, `CHECK9`) rather than containing executable test logic itself.

Important visible symbols and patterns:

- Offload entry functions named like `__omp_offloading_*_main_l299`, `_l328`, `_l368`, `_l407`, `_l446`, `_l477`, `_l505`, `_l535`, `_l561`.
- Nested outlined regions:
  - `.omp_outlined` for teams/distribute regions.
  - `.omp_outlined.omp_outlined` for nested parallel/for/simd regions.
- OpenMP runtime calls checked:
  - `__kmpc_fork_teams`
  - `__kmpc_fork_call`
  - `__kmpc_for_static_init_4`
  - `__kmpc_for_static_fini`
  - `__kmpc_dispatch_init_4`
  - `__kmpc_dispatch_next_4`
  - `__kmpc_dispatch_deinit`
  - `__tgt_target_kernel`
- Host fallback paths are checked through `omp_offload.failed` blocks, which call the generated host fallback offload function directly.
- Offload launch ABI is checked through stack-built `__tgt_kernel_arguments` structures with fields for argument count, base pointers, mapped pointers, sizes, map types, mapper arrays, trip count, and launch dimensions.
- Loop metadata is significant: many loads/stores/calls are expected to carry `!llvm.access.group`, and loop backedges reference `!llvm.loop` metadata. This suggests the test is sensitive to SIMD/vectorization metadata preservation.
- Several anonymous closure/lambda captures are represented by structs such as `[[CLASS_ANON_5]]`, `[[CLASS_ANON_6]]`, and calls like `_ZZZ4mainENK3$_0clEvENKUlvE4_clEv`.

The chunk checks both 32-bit-style and 64-bit-style lowering differences. `CHECK3`/`CHECK7` show 4-byte pointer alignment patterns, while `CHECK5`/`CHECK9` show 8-byte host pointer alignment. In `CHECK9`, loop bounds and captured scalar values are often widened to `i64` for offload entry arguments, then truncated back to `i32` inside outlined OpenMP loops.

Integration role: this file is part of Clang’s regression suite. Its purpose is to lock down exact LLVM IR shape for OpenMP offloading codegen, including runtime ABI calls, argument packing, scheduling kind constants, loop bounds, chunk sizes, and fallback behavior. Changes in Clang OpenMP lowering, target ABI layout, runtime call signatures, or metadata emission can break this test.

Risks and fragility:

- Highly brittle `CHECK-NEXT` sequencing means harmless IR reordering, naming, or cleanup can fail the test.
- Runtime schedule constants are asserted directly, e.g. `i32 92`, `91`, `35`, `34`, `33`; these are ABI-sensitive and require care when changing OpenMP scheduling lowering.
- The test depends on exact pointer alignment and data model assumptions.
- Several casts appear suspicious by modern IR-reading standards, such as storing `i32` into an `i64` alloca then loading `i64`; these are expected-codegen details here, not necessarily source-level intent.
- Offload argument arrays use `[5 x ptr]` or `[6 x ptr]` depending on whether `ch` is captured; map size/map type globals must stay consistent with those counts.

Study notes:

- Read this as expected IR, not as hand-written implementation.
- The repeated structure corresponds to variants of the same OpenMP construct: host setup, target launch, teams fork, distribute loop, nested parallel loop, SIMD body, final iteration update.
- The core loop body is consistently `A[i] = B[i] + C[i]`.
- The test is mainly about how that simple body is wrapped by OpenMP offload, teams, distribute, parallel-for, SIMD, schedule, and chunk-size machinery.
