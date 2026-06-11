## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a `FileCheck`-driven LLVM IR regression slice for Clang OpenMP offload codegen. The visible checks validate how host code packages target-launch arguments and how device entrypoints lower `target teams distribute parallel for` regions into `teams` plus nested worker loops, with both direct device launch and host fallback paths.

Purpose and visible coverage:
- Verifies host-side packing for multiple offload regions via `__tgt_target_kernel`, using `[[STRUCT___TGT_KERNEL_ARGUMENTS]]`, `DOTOFFLOAD_BASEPTRS`, `DOTOFFLOAD_PTRS`, `DOTOFFLOAD_MAPPERS`, `DOTOFFLOAD_SIZES`, and per-region `@.offload_maptypes*` / `@.offload_sizes*`.
- Checks fallback control flow: each `__tgt_target_kernel` call branches to `omp_offload.failed*` and directly calls the outlined host implementation if launch fails.
- Covers both VLA-backed offload (`main`, lines `l139/l143/l147/l151/l155`) and fixed-size array/template cases (`_Z5tmainIiLi10EEiT_`, lines `l112/l116/l120/l124/l128`).
- Confirms nested outlining structure: top-level offload entrypoint, `teams` outlined function via `__kmpc_fork_teams`, then inner parallel work via `__kmpc_fork_call`.

Important symbols and lowering patterns:
- Offload runtime: `__tgt_target_kernel` and region symbols like `@..._main_l139.region_id`.
- OpenMP runtime: `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit`.
- LLVM intrinsics: `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.
- Captured-loop math is explicit and repeated: `sub`, `sdiv`, `sub 1`, then `add 1` to derive trip counts and `num_iterations` for kernel args.
- Extra captured scalar state appears as `DOTCAPTURE_EXPR_*` / `DOTCAPTURE_EXPR__CASTED*`; visible regions `l147` and `l155` add a fifth mapped/captured argument compared with `l139/l143/l151`.

Scheduling behavior visible in the IR:
- Some outlined loops use `__kmpc_for_static_init_4`, showing static schedule lowering.
- Other outlined loops use `__kmpc_dispatch_init_4` / `__kmpc_dispatch_next_4`, showing dispatch-style schedule lowering.
- Chunk-sensitive variants are visible where the captured scalar `M` is forwarded into scheduling runtime calls instead of a constant chunk.
- Dispatch-based cases also check metadata propagation with `!llvm.access.group` and `!llvm.loop`.

ABI/data-model notes from `CHECK15` vs `CHECK17`:
- The two check families validate materially different layouts: `CHECK15` is pointer/alignment/i32-heavy, while `CHECK17` widens many offload-facing values to `i64` and uses 8-byte alignment.
- `CHECK17` explicitly checks zext/trunc boundaries between source `i32` loop vars and widened offload/kernel ABI values. This is important for regressions in argument marshalling and outlined function signatures.

Integration role:
- This is not executable feature code; it is a compiler regression test that locks down emitted IR for OpenMP offload lowering.
- It sits at the boundary between Clang codegen and the OpenMP/libomptarget runtime ABI, especially around captured scalars, VLAs, mapping tables, and schedule-specific runtime selection.

Risks and fragility:
- Extremely brittle to benign IR shape changes: symbol numbering, temporary structure, alignment, or runtime-call argument order changes will break the test.
- The `CHECK17` path visibly widens values to `i64` and later narrows some loop bounds back to `i32`; if real trip counts exceeded 32-bit range, this pattern would deserve scrutiny.
- Repetition across many line-specific regions increases maintenance cost and makes it easy to miss inconsistent updates between static and dispatch variants.

Study notes:
- Read this chunk as a matrix: host launch packing, fallback call, top-level offload entrypoint, `teams` outlined function, then inner worker outlined function.
- Compare `l139` vs `l143`, `l147` vs `l155`, and template `l112/l116/l120/l124/l128` to see how schedule style and extra captured chunk expressions change runtime entrypoints and kernel-argument counts.
- The `CHECK15`/`CHECK17` split is the fastest way to understand which assertions are semantic and which are ABI-width specific.
