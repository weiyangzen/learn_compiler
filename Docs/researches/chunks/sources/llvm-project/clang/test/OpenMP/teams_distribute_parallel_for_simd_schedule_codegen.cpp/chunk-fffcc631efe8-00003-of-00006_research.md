## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_schedule_codegen.cpp`

Partial chunk of a Clang OpenMP codegen test containing `FileCheck` expectations for generated LLVM IR, mainly under `CHECK13` and `CHECK14`. It validates host-side target launching plus outlined device/host-fallback functions for `teams distribute parallel for simd` constructs with different schedule forms.

Important visible symbols include `main`, template instantiation `_Z5tmainIiLi10EEiT_`, and offload outlined functions named like `__omp_offloading_..._main_l154`, `l159`, `l164`, `l169`, `l174`, plus template-region functions `...__Z5tmainIiLi10EEiT__l122`, `l127`, `l132`, `l137`, `l142`. Each offload region has layered outlines: a target entry, a `teams` outlined function, and an inner parallel-for outlined function.

The test checks OpenMP runtime ABI calls and argument lowering: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`. It also checks construction of `__tgt_kernel_arguments`, offload base pointer arrays, pointer arrays, mapper arrays, size arrays, maptype globals, null mapper slots, launch trip counts, and fallback calls on `__tgt_target_kernel` failure.

The visible IR exercises both fixed-size array handling in `tmain` (`[10 x i32]`) and VLA-style handling in `main`, including `llvm.stacksave`, dynamic `alloca`, `llvm.memcpy` of offload size tables, and `llvm.stackrestore`. Loop bounds are repeatedly lowered through captured expressions, integer casts between `i32` and `i64`, static scheduling setup, dispatch scheduling setup, and final-iteration handling via `.omp.final.then`.

Schedule behavior is encoded through numeric OpenMP runtime schedule values such as `92`, `34`, `33`, `35`, `91`, and `1073741859`. The chunk distinguishes static-style initialization paths from dispatch-based paths, including chunk-size propagation from `M` through captured variables into runtime calls.

Dependencies are Clang OpenMP codegen, LLVM IR syntax, FileCheck variable matching, OpenMP runtime ABI contracts, and libomptarget kernel-launch ABI layout. The test is tightly integrated with ABI-level expectations rather than source-level semantics.

Risks: this is intentionally brittle IR checking. Changes to outlining names, metadata numbering, schedule enum values, `__tgt_kernel_arguments` layout, pointer/capture lowering, access-group metadata emission, or fallback-call shape can break the test even if source behavior remains correct. The visible `i32` loads/stores through `i64` allocas are especially ABI/codegen-sensitive and should be studied as expected generated IR, not hand-written style.

Study notes: follow one region end to end: host builds offload arrays, fills `__tgt_kernel_arguments`, calls `__tgt_target_kernel`, falls back to the outlined function on failure, then the outlined function forks teams, then teams fork parallel workers, then the inner worker stores `0` into `A[i]`. Compare `l122/l127` static forms, `l132/l142` captured chunk-size forms, and `l137/l169/l174` dispatch forms to understand the schedule-codegen variants.
