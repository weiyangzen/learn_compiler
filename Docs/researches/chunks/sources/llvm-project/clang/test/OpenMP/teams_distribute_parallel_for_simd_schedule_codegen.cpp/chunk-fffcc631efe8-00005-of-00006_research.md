## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_schedule_codegen.cpp`

This chunk is FileCheck-based expected LLVM IR for Clang OpenMP code generation tests. It validates `teams distribute parallel for simd` scheduling and offload lowering across several target/configuration check prefixes, especially `CHECK19`, `CHECK21`, and `CHECK23`.

Purpose: the visible IR checks confirm that Clang emits correct host/device outlining, OpenMP runtime calls, target kernel argument packaging, fallback paths, VLA handling, and SIMD loop metadata for multiple source locations such as `main_l154`, `main_l159`, `main_l164`, `main_l169`, `main_l174`, and template instantiation `_Z5tmainIiLi10EEiT_`.

Important symbols and patterns:
- `@__tgt_target_kernel` launches offloaded kernels using populated `__tgt_kernel_arguments`.
- `@__kmpc_fork_teams` starts teams regions inside device entry functions.
- `@__kmpc_fork_call` creates nested parallel regions inside teams/distribute lowering.
- `@__kmpc_for_static_init_4` / `@__kmpc_for_static_fini` validate static scheduling forms.
- `@__kmpc_dispatch_init_4`, `@__kmpc_dispatch_next_4`, and `@__kmpc_dispatch_deinit` validate dynamic/runtime-style dispatch lowering in selected schedule cases.
- `llvm.stacksave.p0` / `llvm.stackrestore.p0` and VLA allocas validate variable-length array codegen in `main`.
- `llvm.access.group` and `llvm.loop` metadata checks ensure SIMD/access metadata is attached to generated loop operations.
- Offload mapping arrays such as `DOTOFFLOAD_BASEPTRS`, `DOTOFFLOAD_PTRS`, `DOTOFFLOAD_SIZES`, `DOTOFFLOAD_MAPPERS`, plus globals like `.offload_sizes.*` and `.offload_maptypes.*`, verify captured scalar and array mapping ABI details.

Dependencies are LLVM IR textual conventions, Clang OpenMP codegen, FileCheck variable syntax, OpenMP runtime ABI calls, and target offload ABI structures. The checks are architecture-sensitive in places: `CHECK21` shows 64-bit pointer/VLA indexing behavior with `i64` stack sizes and align 8 for pointers, while `CHECK23` shows 32-bit-style pointer/index behavior with align 4 and `i32` VLA sizing.

Integration role: this test guards Clang’s generated IR for OpenMP combined constructs, ensuring source-level schedule clauses and captured variables lower consistently into runtime calls, outlined functions, offload kernel argument blocks, and host fallback calls. It also exercises template-generated code through `_Z5tmainIiLi10EEiT_`.

Risks:
- Very brittle `CHECK-NEXT` sequences: harmless IR reordering, naming, alloca layout, or metadata numbering changes can break the test.
- Runtime schedule magic constants are checked directly, e.g. `i32 92`, `34`, `33`, and `1073741859`; these are ABI-sensitive and hard to interpret locally.
- The chunk starts and ends mid-file, so run lines, original C++ pragmas, full check-prefix matrix, declarations, attributes, and metadata definitions are not visible.
- Large repeated blocks make maintenance error-prone; similar outlined functions differ subtly in schedule kind, chunk argument capture, dispatch vs static calls, and pointer width assumptions.

Study notes:
- Compare `main_l154` / `main_l159` style regions with `main_l164` / `main_l174`: the latter carry an extra captured `M`/chunk expression into `__kmpc_for_static_init_4` or dispatch init.
- Static outer distribution commonly uses `__kmpc_for_static_init_4` followed by nested `__kmpc_fork_call`; dynamic-like inner schedules use dispatch init/next/deinit.
- Host fallback paths call the outlined offload function directly after failed `__tgt_target_kernel`.
- The template function checks repeat the same schedule shapes over fixed `[10 x i32]` arrays, while `main` uses a VLA and stack save/restore.
