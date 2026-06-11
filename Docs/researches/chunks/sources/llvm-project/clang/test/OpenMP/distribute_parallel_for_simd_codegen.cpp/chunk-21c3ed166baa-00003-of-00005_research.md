## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_codegen.cpp`

This chunk is a generated-code expectation block for Clang OpenMP offload codegen. It is mostly `FileCheck` comments validating LLVM IR for `target teams distribute parallel for simd`-style constructs in `main` and templated `tmain<int>` regions.

Purpose:
- Verifies host-side offload setup through `@__tgt_target_kernel`.
- Verifies fallback calls to outlined target-region functions when offload fails.
- Verifies device-side outlined functions for teams, distribute, parallel, and SIMD loop lowering.
- Covers both apparent 64-bit ABI expectations in `CHECK9` and 32-bit ABI expectations in `CHECK11`.

Important symbols and patterns:
- `@__tgt_target_kernel`: central offload runtime entry; each region passes a region id, `kernel_args`, and a trip count.
- `[[STRUCT___TGT_KERNEL_ARGUMENTS]]`: expected packed runtime argument structure. The test checks field-by-field stores for argument counts, base pointer arrays, pointer arrays, sizes, map types, launch dimensions, and flags.
- `DOTOFFLOAD_BASEPTRS`, `DOTOFFLOAD_PTRS`, `DOTOFFLOAD_MAPPERS`: per-region mapping arrays. Visible cases use `[5 x ptr]` for `n,a,b,c,null` and `[6 x ptr]` where `ch` is also mapped.
- Offload regions include templated names such as `__Z5tmainIiET_v_l42`, `l50`, `l58`, `l66`, `l74`, `l82`, `l90`, and main-region names such as `_main_l368`, `_main_l407`, `_main_l446`, etc.
- OpenMP runtime calls checked include `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.
- Scheduling constants are ABI/codegen-sensitive: visible checks include `92`, `91`, `34`, `33`, and `35`.
- Loop metadata is checked via `!llvm.access.group` and `!llvm.loop`, confirming SIMD/access-group emission around loop bodies.

Dependencies and integration role:
- Depends on Clang’s OpenMP code generator, LLVM IR naming conventions, OpenMP device runtime ABI, and FileCheck regex stability.
- Integrates as a regression test for host/device OpenMP lowering, especially the exact runtime-call shape and mapping argument layout.
- The visible `CHECK11` section validates 32-bit pointer-size/alignment behavior: pointer allocas and stores use align `4`, and outlined callbacks pass `i32` loop bounds instead of the `i64` forms seen in `CHECK9`.

Risks:
- Very brittle by design: small IR structural changes, runtime ABI changes, altered scheduling constants, or different outlined-function naming can break the test.
- The checks assert precise ordering of stores into `__tgt_kernel_arguments`; runtime struct layout changes require coordinated updates.
- The repeated blocks make maintenance error-prone, especially around line-number-derived region names and `.offload_sizes.N` / `.offload_maptypes.N`.
- ABI sensitivity is high: 32-bit vs 64-bit paths differ in argument widths, alignments, and loop-bound passing.

Study notes:
- Read each offload site as a three-part pattern: build map arrays, fill `kernel_args`, call `__tgt_target_kernel`; on failure, call the outlined region directly.
- Device region wrappers call `__kmpc_fork_teams`, then nested outlined functions split teams/distribute work and parallel work.
- The innermost loop body is simple array addition, e.g. load `B[i]`, load `C[i]`, add, store to `A[i]`; surrounding IR exists to validate OpenMP scheduling and SIMD lowering, not algorithm complexity.
- Dynamic/chunked schedules are visible where `CH` is captured and passed into static or dispatch initialization.
