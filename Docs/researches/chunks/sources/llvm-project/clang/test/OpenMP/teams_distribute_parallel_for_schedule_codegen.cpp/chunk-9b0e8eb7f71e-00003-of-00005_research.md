## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a FileCheck-heavy Clang OpenMP codegen test. It validates LLVM IR generated for `target teams distribute parallel for` schedule variants, especially offload kernel argument packing and nested teams/distribute/parallel-for lowering.

Important visible symbols and flows:
- `main` creates `n = 100`, a VLA `int a[n]`, `m = 10`, launches several offloaded regions, then calls templated `_Z5tmainIiLi10EEiT_`.
- Offload entry wrappers include `..._main_l148`, `..._main_l153`, `..._main_l158`, `..._main_l163`, `..._main_l168`, plus templated regions `...__Z5tmainIiLi10EEiT__l116`, `l121`, `l126`, `l131`, `l136`.
- Host-side launch uses `__tgt_target_kernel` with a populated `__tgt_kernel_arguments` struct: argument count, base pointers, pointers, sizes, maptypes, mapper slots, tripcount, and zeroed launch dimensions.
- Fallback paths call the outlined offload function directly on `omp_offload.failed`.
- Device-side lowering uses `__kmpc_fork_teams`, then outer distribute worksharing, then nested `__kmpc_fork_call` for the parallel region.
- Static scheduling paths use `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`.
- Dynamic-style scheduling paths use `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`, with loop metadata/access groups checked on some loops.

The chunk contrasts at least two check prefixes:
- `CHECK15` expects 32-bit-ish ABI details: pointer allocas aligned to 4, VLA count and captured values often `i32`, `llvm.memcpy.p0.p0.i32`.
- `CHECK17` expects 64-bit pointer/size handling: pointer allocas aligned to 8, VLA size and captured offload scalars carried as `i64`, `llvm.memcpy.p0.p0.i64`, and explicit `zext`/`trunc` around loop bounds passed through varargs.

Dependencies are LLVM IR intrinsics, libomptarget ABI calls, OpenMP runtime `__kmpc_*` calls, generated offload metadata globals such as `.offload_sizes.*`, `.offload_maptypes.*`, region IDs, and FileCheck regex captures.

Integration role: this is a regression test for Clang’s OpenMP offload lowering. It anchors exact ABI-sensitive IR patterns for kernel argument layout, VLA mapping size computation, template-region offload, schedule chunk-size propagation, fallback behavior, and target-dependent integer/pointer width differences.

Risks and study notes:
- The test is intentionally brittle: small ABI, alignment, vararg promotion, or scheduling-codegen changes will require coordinated FileCheck updates.
- Watch the duplicated region structure; `l148/l153` and `l116/l121` look similar static cases, while `l158/l168` and `l126/l136` include captured `m` chunk-size behavior.
- The dynamic schedule checks are the most ABI-sensitive because they combine previous distribute bounds, runtime dispatch calls, and loop metadata.
- For debugging failures, first identify the active check prefix, then compare argument width/alignment, offload argument count, runtime scheduling call kind, and fallback function signature.
