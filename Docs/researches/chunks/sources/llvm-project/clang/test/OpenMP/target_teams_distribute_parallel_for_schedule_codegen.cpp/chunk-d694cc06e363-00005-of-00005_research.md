## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a large `FileCheck` expectation block for Clang OpenMP code generation, specifically `CHECK19` output for `target teams distribute parallel for schedule(...)` variants in a templated `tmain<int, 10>`-style function. It validates both host-side offload launch setup and device-side outlined OpenMP runtime calls.

Important visible symbols and patterns:

- Host launch path builds `__tgt_kernel_arguments` objects and calls `__tgt_target_kernel`.
- Mapping arrays are checked explicitly: `.offload_baseptrs`, `.offload_ptrs`, `.offload_mappers`, plus `.offload_sizes.*` and `.offload_maptypes.*`.
- Failed offload paths branch to `omp_offload.failed*` and directly call the generated outlined target function as host fallback.
- Device entry functions include generated names for source line variants `l112`, `l116`, `l120`, `l124`, and `l128`.
- Teams regions call `__kmpc_fork_teams`.
- Nested parallel regions call `__kmpc_fork_call`.
- Static loop lowering uses `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`.
- Dynamic/dispatched lowering uses `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.
- The loop body writes `0` into `A[i]`, where `A` is checked as a nonnull aligned pointer to `[10 x i32]`.

The chunk compares several schedule forms. Some variants pass only `A` plus a dynamic pointer slot, producing two mapped entries. Others capture `m` / `.capture_expr.` as an `i32`, producing three mapped entries and additional outlined function parameters. The captured chunk size is propagated into runtime calls, either as the last argument to `__kmpc_for_static_init_4` or to `__kmpc_dispatch_init_4`.

Integration role: this is an ABI-sensitive Clang regression test. It pins the LLVM IR contract between Clang’s OpenMP codegen and both libomptarget (`__tgt_target_kernel`, `__tgt_kernel_arguments`) and the OpenMP device runtime (`__kmpc_*`). It also checks metadata-sensitive dynamic loop code with `!llvm.access.group` and `!llvm.loop`.

Risks and maintenance notes:

- The checks are intentionally brittle: temporary numbering, alignment, exact runtime schedule constants, and outlined function shapes are all part of the expected output.
- Pointer alignment is visibly `align 4`, so this `CHECK19` variant appears tied to a 32-bit pointer/data-layout configuration.
- Runtime schedule constants such as `92`, `34`, `33`, and `1073741859` are important but opaque in the chunk; changing OpenMP schedule encoding will require coordinated test updates.
- Kernel argument struct field ordering is ABI-relevant here. Reordering or changing `__tgt_kernel_arguments` initialization would break this test even if source behavior looked equivalent.
- The chunk is only the final part of the file, so command lines, earlier check prefixes, source pragmas, and metadata definitions are not visible here.
