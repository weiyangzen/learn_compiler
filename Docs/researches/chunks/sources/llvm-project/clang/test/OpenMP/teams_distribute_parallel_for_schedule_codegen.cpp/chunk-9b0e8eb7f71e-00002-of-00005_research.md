## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is mostly `FileCheck` expectations for Clang OpenMP code generation around `teams distribute parallel for schedule(...)` with target offloading. It validates emitted LLVM IR for host-side offload setup, device-entry fallback calls, outlined teams functions, nested parallel outlined functions, static scheduling, dynamic/guided dispatch scheduling, VLA mapping, template instantiation, and ABI differences across check prefixes.

Important visible symbols and patterns:

- `CHECK7`, `CHECK13`, and `CHECK15` are separate expected-output variants, likely for different target triples/data layouts or compilation modes.
- Host launches use `@__tgt_target_kernel(...)` with a `__tgt_kernel_arguments` struct populated field-by-field:
  - argument count/version-like fields at indices `0` and `1`
  - base pointers, device pointers, sizes, maptypes at indices `2` through `5`
  - mapper/extra pointers set to null
  - tripcount stored at index `8`
  - team/thread arrays zeroed at indices `10` and `11`
- Failed offload paths branch to `omp_offload.failed*` and directly call the generated target entry function with captured arguments plus `ptr null` dynamic pointer.
- Device-side region entries include mangled names such as:
  - `__ZN2SSIiLi123ELx456EE3fooEv_l35`, `_l40`, `_l45`, `_l51`, `_l57`
  - `_main_l148`, `_main_l153`, `_main_l158`, `_main_l163`, `_main_l168`
  - `__Z5tmainIiLi10EEiT__l116`, `_l121`, `_l126`, `_l131`, `_l136`
- Teams regions are lowered through `__kmpc_fork_teams`.
- Inner parallel regions are lowered through `__kmpc_fork_call`.
- Static scheduling uses `__kmpc_for_static_init_4` and `__kmpc_for_static_fini`.
- Dynamic-style scheduling uses `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.

The chunk exercises several schedule encodings. Static distribute/team scheduling repeatedly passes schedule code `92` for the outer combined loop and `34` for inner static worksharing. Some tests use `33` with an explicit chunk size such as `61`, and dynamic dispatch paths use `35` or `1073741859`, followed by `dispatch_next`. These numeric schedule constants are ABI-sensitive and are a major reason this test is brittle but valuable.

The visible generated loops all write zeroes into arrays:

- Template/member case: `SS<i,123,456>::foo()` stores `0` into `this->a[i]` for indices `0..122`.
- `main` case: creates `n = 100`, a VLA `a[n]`, and `m = 10`; offloads several regions over `0..n-1`.
- `tmain<int,10>` case: uses fixed array `[10 x i32]` and offloads several regions over `0..9`.

Dependencies are all OpenMP/offload codegen and runtime ABI related:

- `__tgt_target_kernel`
- `__kmpc_fork_teams`
- `__kmpc_fork_call`
- `__kmpc_for_static_init_4`
- `__kmpc_for_static_fini`
- `__kmpc_dispatch_init_4`
- `__kmpc_dispatch_next_4`
- `__kmpc_dispatch_deinit`
- LLVM intrinsics such as `llvm.stacksave`, `llvm.stackrestore`, and `llvm.memcpy`

Integration role: this file locks Clang’s emitted IR shape for OpenMP target teams/distribute/parallel-for scheduling. It checks both host-side kernel argument packing and device-side outlined function structure, so changes in OpenMP lowering, target ABI layout, schedule constants, captured variable handling, or pointer-size alignment will surface here.

Risks and brittleness:

- Very sensitive to exact IR ordering, temporary numbering, alignment, and alloca layout.
- Numeric schedule constants are opaque in the check text; maintainers need to know the OpenMP runtime schedule enum mapping.
- Multiple target-width variants are visible: `CHECK13` uses 8-byte pointer alignment and `i64` casts, while `CHECK15` uses 4-byte pointer alignment and `i32` casts.
- Several captured scalar values are stored into pointer arrays as integer values, so ABI/data-layout mismatches could be easy to miss without these checks.
- Access-group and loop metadata checks such as `!llvm.access.group` and `!llvm.loop` make the dynamic dispatch paths additionally sensitive to metadata-generation changes.

Study notes:

- Read the test as a lowering contract, not as normal C++ logic.
- Track each offload region in three layers: host `__tgt_target_kernel` setup, top-level device entry, then teams/parallel outlined functions.
- For schedule behavior, compare the runtime calls: static schedules end with `for_static_fini`; dynamic dispatch schedules use `dispatch_init`, repeated `dispatch_next`, then `dispatch_deinit`.
- The `CHECK13` and `CHECK15` sections are useful for studying how the same OpenMP constructs differ across 64-bit and 32-bit ABI expectations.
