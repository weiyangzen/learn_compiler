## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_codegen.cpp`

This chunk is a FileCheck-heavy OpenMP codegen test fragment for Clang, validating LLVM IR generated for `target teams distribute parallel for simd`-style constructs and related scheduling variants. The visible content is almost entirely `// CHECK11` expectations for outlined offload functions, nested OpenMP runtime calls, target kernel argument packing, and templated instantiation paths.

Important symbols and patterns visible:

- Offload entry functions named like `__omp_offloading_..._main_l446`, `_main_l477`, `_main_l505`, `_main_l535`, `_main_l561`, and templated variants under `_Z5tmainIiET_v_l42`, `_l50`, `_l58`, `_l66`, `_l74`, `_l82`.
- Nested outlined functions:
  - `.omp_outlined` for teams/distribute regions.
  - `.omp_outlined.omp_outlined` for inner parallel-for-simd regions.
- Runtime calls under test:
  - `__tgt_target_kernel` for device offload launch.
  - `__kmpc_fork_teams` for teams regions.
  - `__kmpc_fork_call` for nested parallel regions.
  - `__kmpc_for_static_init_4` / `__kmpc_for_static_fini` for static loop scheduling.
  - `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit` for dynamic/dispatched scheduling.
- Kernel argument ABI setup through `__tgt_kernel_arguments`, with fields populated for argument count, base pointers, device pointers, sizes, maptypes, trip count, and launch dimensions.
- OpenMP loop state variables: `.omp.iv`, `.omp.lb`, `.omp.ub`, `.omp.stride`, `.omp.is_last`, `.omp.comb.lb`, `.omp.comb.ub`, and captured expressions for loop bounds/chunk size.
- Metadata checks for vectorization/access groups: `!llvm.access.group` and `!llvm.loop` are repeatedly asserted around SIMD loop bodies.

The checked computation is simple array elementwise addition. In non-template visible cases it uses `double` arrays (`fadd double`, `getelementptr double`); in templated `tmain<int>` cases it uses `i32` arrays and integer `add nsw`. This makes the test cover both generic C++ template instantiation and concrete floating-point codegen paths.

Dependencies are LLVM/Clang test infrastructure and OpenMP runtime ABI names. The test relies on FileCheck regex variables such as `[[GLOB1]]`, `[[GLOB2]]`, `[[GLOB3]]`, `[[ATTR1]]`, `[[META31]]`, and access-group captures. It is tightly coupled to Clang’s LLVM IR emission shape and to OpenMP runtime scheduling enum values, visible as numeric schedule arguments such as `91`, `92`, `34`, `33`, and `35`.

Integration role: this file guards Clang OpenMP offload lowering. It verifies that combined constructs are decomposed into the expected host fallback functions, target kernel launches, teams outlining, nested parallel outlining, loop-bound propagation, chunk-size capture, and SIMD metadata emission. It also checks fallback behavior after failed `__tgt_target_kernel` calls, where the generated host offload function is invoked directly.

Risks and maintenance notes:

- The checks are brittle by design: small IR generation changes, runtime ABI argument ordering changes, or metadata placement changes can break many lines.
- Numeric scheduling constants are opaque in the check output; regressions can be hard to interpret without mapping them back to OpenMP schedule kinds.
- The chunk shows repeated patterns across line-specific kernels. Updating one schedule/lowering behavior likely requires synchronizing several near-identical check blocks.
- Since this is a partial chunk, declarations, run lines, target triples, earlier `CHECK11` variable definitions, and the source OpenMP pragmas are not visible here; conclusions should be limited to the generated-IR expectations shown.

Study notes: read this as an ABI/codegen contract, not application logic. Track each region in three layers: host/offload wrapper, teams outlined function, inner parallel-for outlined function. Then compare how static, chunked static, and dispatch-based scheduling differ in runtime calls and loop structure.
