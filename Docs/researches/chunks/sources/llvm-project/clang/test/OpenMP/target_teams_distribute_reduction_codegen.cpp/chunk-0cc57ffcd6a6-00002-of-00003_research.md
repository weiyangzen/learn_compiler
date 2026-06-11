## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_reduction_codegen.cpp`

This chunk is a FileCheck-heavy Clang OpenMP codegen test. It validates emitted LLVM IR for `target teams distribute reduction` regions, including device entry wrappers, outlined team functions, reduction helper functions, host offload launching, and host fallback calls.

Important visible symbols and patterns:

- Offload entry functions use mangled names like `__omp_offloading_...__Z5tmainIiET_v_l66`, `..._l71`, `..._l77`, `..._l83`, and `..._main_l209` through `..._main_l260`.
- Each target region wrapper calls `__kmpc_fork_teams`, passing captured reduction variables and sometimes `vec`.
- Each outlined teams function emits the same loop skeleton: `__kmpc_for_static_init_4`, clamp upper bound to `1`, inner loop over `i`, `__kmpc_for_static_fini`, then `__kmpc_reduce`.
- Reductions are checked through both serialized reduction case `1` and atomic reduction case `2`.
- Runtime dependencies visible in IR checks include `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_reduce`, and `__kmpc_end_reduce`.

The chunk covers reductions for integer arithmetic, logical, bitwise, min, and max operations. Identity values are explicitly checked: `0` for add/or/xor, `1` for multiply/logical-and, `-1` for bitwise-and, `INT_MIN` for max, and `INT_MAX` for min. Bitwise reductions use `atomicrmw and/or/xor`; max/min use `atomicrmw max/min`; multiply and logical boolean reductions use `cmpxchg` loops because LLVM has no simple `atomicrmw mul` or short-circuit logical atomic form.

The `CHECK3` section also checks host-side offload launch construction. `main` and `_Z5tmainIiET_v` allocate `__tgt_kernel_arguments`, base pointer arrays, pointer arrays, mapper arrays, and store `.offload_sizes.*` / `.offload_maptypes.*` before calling `__tgt_target_kernel`. On failure, control branches to `omp_offload.failed*` and calls the generated host fallback region directly.

Risks and study notes:

- These checks are brittle by design: they lock down exact IR structure, alignment, reduction identities, atomic forms, and runtime ABI calls.
- `CHECK1` uses 64-bit pointer-style IR details such as `i64` GEP indexes and align 8; `CHECK3` visibly checks a 32-bit-flavored variant with align 4 and `i32` GEP indexes.
- Boolean reductions are represented as `i8` storage plus `icmp ne` / `zext`, so changes in Clang’s bool lowering would affect many lines.
- The important semantic invariant is that OpenMP reduction combination happens through the runtime reduction protocol, with atomic fast paths where possible and helper reduction functions for runtime-managed combination.
