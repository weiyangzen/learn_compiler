## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_dist_schedule_codegen.cpp`

This chunk is a large FileCheck expectation block for Clang OpenMP code generation around `target teams distribute parallel for simd` with distribution scheduling. It verifies emitted LLVM IR for both offload-enabled paths and host-only/SIMD lowering variants across visible check prefixes `CHECK11`, `CHECK13`, and `CHECK15`.

Important symbols and runtime calls:
- `main` sets up `n = 100`, allocates a VLA, initializes `m = 10`, then emits multiple OpenMP loop regions.
- `_Z5tmainIiLi10EEiT_` is a templated test function specialization using a fixed `[10 x i32]` array and `m = 10`.
- Offload regions are named with generated symbols such as `__omp_offloading_..._main_l100`, `main_l104`, `main_l108`, and templated variants at `l81`, `l85`, `l89`.
- Host-side offload launch uses `__tgt_target_kernel` with populated `__tgt_kernel_arguments`.
- Fallback paths call the generated outlined region directly when `__tgt_target_kernel` returns nonzero.
- Device/team entry points call `__kmpc_fork_teams`.
- Nested parallel work calls `__kmpc_fork_call`.
- Loop distribution uses `__kmpc_for_static_init_4` and `__kmpc_for_static_fini`.

Visible configuration being checked:
- Kernel argument records store counts, base pointer arrays, pointer arrays, size arrays, map type arrays, mapper arrays, trip counts, and zeroed launch dimensions.
- Mapped values include scalar `n`, VLA size, VLA pointer, scalar `m`, fixed array `A`, and null dynamic pointer slots.
- VLA byte sizes are computed as `vla_extent * 4`, then stored into `.offload_sizes` entries.
- Static scheduling uses OpenMP runtime schedule constants visible as `92`, `91`, and `34`; the chunk checks both default chunk size `1` and variable chunk size loaded from `m`.
- SIMD metadata is represented through `!llvm.access.group` and loop metadata references such as `!llvm.loop`.

Integration role:
- This is a regression test for Clang’s OpenMP lowering pipeline, especially the ABI shape between generated host code, target offload runtime calls, outlined team functions, nested parallel-for functions, and SIMD loop metadata.
- It exercises both dynamic VLA cases in `main` and fixed-size template-array cases in `_Z5tmainIiLi10EEiT_`.
- The offload path validates `__tgt_target_kernel` packing; the fallback path validates that generated outlined functions remain callable on the host with matching argument order and types.

Risks and fragility:
- The checks are highly sensitive to LLVM IR spelling, temporary numbering, alignment, generated outlined function structure, and runtime argument layout.
- Any OpenMP lowering refactor, opaque-pointer ABI change, schedule constant change, or kernel argument struct layout change could require broad updates.
- The 32-bit vs 64-bit differences are visible: some variants use `i64` VLA extents and pointer alignment `8`, while others use `i32` extents and pointer alignment `4`.
- The chunk starts mid-check, so earlier declarations, RUN lines, global constants, and source pragmas are not visible; conclusions should stay limited to the checked IR shown here.

Study notes:
- Follow one region at a time: host launch setup, generated target entry, teams outlined function, then nested parallel-for outlined function.
- The outer `distribute` level partitions combined bounds, then calls a nested `parallel for simd` outlined function with previous lower/upper bounds.
- Fixed trip-count loops over `[10 x i32]` clamp upper bounds to `9`; VLA loops derive upper bounds from `n - 1`.
- The variable `dist_schedule` case is distinguishable by loading captured `m` and passing it as the final chunk-size argument to `__kmpc_for_static_init_4`.
