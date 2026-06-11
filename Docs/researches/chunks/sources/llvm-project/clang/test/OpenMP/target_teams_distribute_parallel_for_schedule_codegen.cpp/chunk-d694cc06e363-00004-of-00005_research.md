## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

Partial view of a Clang LLVM IR FileCheck test for OpenMP `target teams distribute parallel for schedule` codegen. The chunk is dominated by `CHECK17` and `CHECK19` expectations for generated host/device IR around offload regions at source-line-derived names such as `_main_l139`, `_main_l143`, `_main_l147`, `_main_l151`, `_main_l155`, plus templated `tmain<int, 10>` regions `_l112`, `_l116`, `_l120`, `_l124`, and `_l128`.

Important symbols and configurations:
- `main` and `_Z5tmainIiLi10EEiT_` validate host-side offload setup.
- `__omp_offloading_*` functions validate target entry points and nested outlined functions.
- `__tgt_target_kernel` is checked for launching target kernels with `__tgt_kernel_arguments`.
- `__kmpc_fork_teams` launches teams regions; `__kmpc_fork_call` launches nested parallel regions.
- `__kmpc_for_static_init_4` / `__kmpc_for_static_fini` cover static scheduling paths.
- `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit` cover dynamic/dispatched scheduling paths.
- `CHECK17` uses 64-bit-looking lowering for captured values and pointer-aligned allocas; `CHECK19` shows 32-bit-sized captured values and alignments, so the test is comparing ABI-sensitive lowering variants.

The generated logic repeatedly checks loop preconditions, computes captured upper bounds like `n - 1`, initializes combined team-distribute bounds, bounds-clamps upper limits, and emits nested outlined loops that store `0` into `A[i]`. For schedule variants with a runtime chunk size, an extra captured expression is passed through offload argument arrays and into `__kmpc_for_static_init_4` or `__kmpc_dispatch_init_4`.

Dependencies are entirely LLVM/OpenMP codegen/runtime ABI-facing: FileCheck variable syntax, LLVM IR constructs, OpenMP runtime entry points, offload map arrays such as `.offload_sizes.*` and `.offload_maptypes.*`, and metadata like `!nonnull`, `!align`, `!llvm.access.group`, and `!llvm.loop`.

Integration role: this test locks down exact Clang lowering for target offload kernel argument packing, fallback host calls on `__tgt_target_kernel` failure, teams/parallel outlining boundaries, static vs dispatch scheduling runtime calls, VLA mapping, and template-instantiated target regions.

Risks and study notes:
- The checks are brittle by design: small IR naming, outlining, runtime ABI, alignment, or metadata changes can require large updates.
- Schedule-kind magic constants such as `91`, `92`, `34`, and `1073741859` are central to the expectations.
- The host fallback paths are as important as successful offload paths.
- Pay attention to width differences between `CHECK17` and `CHECK19`; they are testing ABI-sensitive behavior, not just control flow.
