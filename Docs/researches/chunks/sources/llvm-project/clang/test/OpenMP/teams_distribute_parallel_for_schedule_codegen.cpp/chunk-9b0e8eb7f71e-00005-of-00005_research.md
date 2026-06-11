## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a FileCheck-heavy Clang OpenMP codegen test fragment. It verifies generated LLVM IR for `target teams distribute parallel for` constructs, especially schedule handling in device/offload paths and fallback host calls.

Purpose:
- Validates OpenMP offload kernel launch setup through `__tgt_target_kernel`.
- Checks construction of `__tgt_kernel_arguments`, including argument count, base pointers, mapped pointers, sizes, map types, mapper slots, tripcount, and zeroed launch metadata.
- Verifies fallback execution labels like `omp_offload.failed*` call the generated outlined functions directly when target launch fails.
- Covers several template/offload regions from `tmain<int, 10>` at logical source lines `l116`, `l121`, `l126`, `l131`, and `l136`.

Important symbols and runtime calls:
- `__tgt_target_kernel`: OpenMP target runtime entry used for device kernel launch.
- `__kmpc_fork_teams`: creates teams-level outlined execution.
- `__kmpc_fork_call`: enters nested parallel regions inside teams/distribute lowering.
- `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`: static loop scheduling setup/teardown.
- `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit`: dynamic/runtime dispatch scheduling path.
- `@.offload_sizes.*`, `@.offload_maptypes.*`: expected offload mapping metadata globals.
- `DOTOFFLOAD_BASEPTRS*`, `DOTOFFLOAD_PTRS*`, `DOTOFFLOAD_MAPPERS*`: generated local arrays passed into target kernel argument structures.
- Outlined functions named like `__omp_offloading_...__Z5tmainIiLi10EEiT__lXXX[.omp_outlined...]`.

Dependencies:
- LLVM FileCheck syntax and generated IR naming conventions.
- Clang OpenMP codegen behavior.
- OpenMP runtime ABI for `libomptarget` and `libomp` entry points.
- The test depends on exact lowering patterns: argument order, scheduling constants, runtime function choice, alignment, metadata attachment, and control-flow label shape.

Integration role:
- Acts as a regression test for Clang’s OpenMP offload lowering.
- The visible region checks both host-side target launch packaging and device/outlined loop bodies.
- It ties OpenMP schedule clauses to concrete runtime ABI calls:
  - Static distribution uses `__kmpc_for_static_init_4`.
  - Dispatch-style scheduling uses `__kmpc_dispatch_*`.
- The generated loop body stores `0` into `A[i]` for a `[10 x i32]` array, making loop bounds and index calculation easy to verify.

Risks:
- Highly brittle by design: small IR naming, alignment, metadata, or control-flow changes can require test updates even if semantics remain correct.
- Runtime scheduling constants such as `i32 92`, `i32 34`, `i32 33`, and `i32 35` are ABI-significant but opaque in this chunk.
- Checks mix target-launch ABI validation with outlined loop-body validation, so failures may be caused by either offload packaging or loop scheduling changes.
- The chunk is partial; earlier RUN lines, source pragmas, global definitions, target triples, and check-prefix setup are not visible.

Study notes:
- Read each offload region as a three-layer lowering: host launch setup, teams outlined function, parallel-for outlined function.
- The regions without `M` pass only `A`; regions with `M` capture it as `DOTCAPTURE_EXPR_` and pass it through teams/parallel outlined calls.
- Static scheduled loops clamp upper bounds to `9`, initialize lower/upper bounds, and use `__kmpc_for_static_fini`.
- Runtime dispatch loops repeatedly call `__kmpc_dispatch_next_4`, then iterate from returned `DOTOMP_LB` to `DOTOMP_UB`.
- Access group and loop metadata on dispatch loops are explicitly checked, so metadata preservation is part of the expected behavior.
