## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_if_codegen.cpp`

This chunk is a `FileCheck`-driven LLVM IR oracle for Clang’s OpenMP codegen around `teams distribute parallel for simd if(...)`, including both host fallback IR and target offload launch IR. The visible coverage is centered on three regions in `tmain<int>` and on local/non-offload variants in `main` and `_Z9gtid_testv`, with separate expectation families under `CHECK11`, `CHECK13`, and `CHECK15`.

Purpose:
- Verify that Clang lowers nested OpenMP constructs into the expected outlined functions and runtime calls.
- Check the split between true parallel execution and serialized fallback when an `if` condition disables parallelism.
- Check offload launch packaging via `__tgt_target_kernel` and the generated outlined device entrypoints.

Important symbols and configuration:
- Template entrypoint: `_Z5tmainIiEiT_`.
- Non-template test entrypoints: `main`, `_Z9gtid_testv`.
- Device/outlined kernels: `__omp_offloading_...__Z5tmainIiEiT__l57`, `l62`, `l67`, plus nested `.omp_outlined` functions.
- Runtime APIs repeatedly asserted:
  - `__tgt_target_kernel`
  - `__kmpc_fork_teams`
  - `__kmpc_fork_call`
  - `__kmpc_serialized_parallel` / `__kmpc_end_serialized_parallel`
  - `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`
- Kernel argument marshalling uses `[[STRUCT___TGT_KERNEL_ARGUMENTS]]`, `.offload_sizes.*`, `.offload_maptypes.*`, baseptr/ptr/mapper arrays.
- The `if` condition is materialized through `[[DOTCAPTURE_EXPR_]]` as `i8`, sometimes widened/casted through `i64` for outlined calls.

Dependencies visible in the chunk:
- OpenMP device runtime and host runtime ABI are hardcoded into the expected IR shape.
- The checks depend on LLVM IR metadata such as `!llvm.access.group` and `!llvm.loop`.
- Dummy callees `_Z3fn1v` through `_Z3fn6v` act as stable side-effect anchors inside loop bodies.

Integration role:
- `l57` models a full teams + parallel lowering where the team region forks a parallel region with `__kmpc_fork_call`.
- `l62` models the serialized-parallel path: instead of a forked parallel region, the outlined code emits `__kmpc_serialized_parallel`, calls the nested outlined body directly, then ends serialization.
- `l67` models an `if`-controlled branch between those two strategies. On the host launch side, the boolean also feeds kernel launch configuration via `select i1 ..., i32 0, i32 1`, and the same condition is rechecked inside the outlined region.
- `CHECK13` and `CHECK15` cover non-offload/local IR forms of the same semantic patterns, especially the difference between access-group annotated SIMD-style loops and plain loops in the false branch.

Risks and brittle points:
- These checks are extremely shape-sensitive: changes in alloca ordering, temporary naming structure, capture representation, or runtime call sequencing will break them even if semantics are unchanged.
- The test is coupled to exact ABI details of `__tgt_target_kernel` argument packing and OpenMP runtime entrypoints.
- The boolean capture path is asserted at low level (`i8` storage, `i64` cast/widening). Any canonicalization in IR generation could require widespread updates.
- Access-group and loop metadata are asserted in some paths but absent in others; this is useful coverage, but also a common source of churn from optimizer/codegen refactors.

Study notes:
- Read this chunk as three lowering tiers: host launcher, teams outlined function, nested parallel/serialized outlined function.
- The clearest semantic contrast is between `l62` and `l67`: `l62` is always serialized, while `l67` branches on the captured `if`.
- The repeated `store i32 100` after loop exit is a useful marker for OpenMP “last iteration/final” handling and helps delimit structured-exit expectations.
- `CHECK13` vs `CHECK15` appears to compare different codegen modes/prefixes for the same source patterns; the important observable difference in this chunk is whether the false branch remains annotated with `!llvm.access.group` or falls back to plain scalar loop IR.
