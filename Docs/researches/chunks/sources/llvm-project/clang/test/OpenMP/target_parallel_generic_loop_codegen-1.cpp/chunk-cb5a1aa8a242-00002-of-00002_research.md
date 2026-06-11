## `sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_codegen-1.cpp`

This chunk is the second half of a Clang OpenMP codegen test, consisting almost entirely of `FileCheck` expectations for generated LLVM IR. The visible checks validate lowering of OpenMP `target parallel generic loop` regions inside constructors, destructors, member functions, and `bar(int)`.

Important checked symbols include C++ global initialization/destruction wrappers such as `__cxx_global_var_init.*`, `_GLOBAL__I_000500`, `_GLOBAL__I_000501`, and `_GLOBAL__sub_I_target_parallel_generic_loop_codegen_1.cpp`; class methods for `SA`, `SB`, `SC`, `SD`, `SE`, and template instances `STI<100>` / `STI<1000>`; and many generated OpenMP outlined functions named like `__omp_offloading_...<source-symbol>_l<line>` plus `.omp_outlined` bodies.

The `OMP-DEfAULT` checks assert target-offload host lowering: stack arrays for `.offload_baseptrs`, `.offload_ptrs`, `.offload_mappers`, population of `__tgt_kernel_arguments`, calls to `__tgt_target_kernel`, and fallback branches to direct outlined-region calls on `omp_offload.failed`. The kernel argument struct fields are checked field-by-field, including argument counts, mapper/sizes/maptypes globals, launch dimensions `[1,0,0]`, and zeroed dynamic/shared-memory-related fields.

The outlined parallel-loop bodies consistently check OpenMP runtime integration through `__kmpc_fork_call`, `__kmpc_for_static_init_4`, and `__kmpc_for_static_fini`. The loop shape is fixed in the visible IR: lower bound `0`, upper bound `9`, stride `1`, static schedule code `34`, per-iteration `i` materialization, and increments to a captured scalar by constants such as `4`, `13`, `116`, `117`, `118`, `1016`, `1017`, and `1018`.

The `CHECK-NTARGET-OMP-DEFAULT` block validates a non-target variant where host code calls generated outlined offload-region functions directly instead of constructing `__tgt_kernel_arguments` and invoking `__tgt_target_kernel`. It also shows ABI-sensitive differences from the earlier checks: pointer allocas/load stores use `align 8`, captured scalar wrappers are frequently widened through `i64`, and `_Z3bari` has `signext` on its `i32` argument.

Integration-wise, this file is a regression test for Clang’s OpenMP code generator and ABI-facing runtime call sequence. It ties frontend C++ semantics, global initialization order, OpenMP outlining, target fallback behavior, and LLVM IR ABI details together through strict textual checks.

Risks are mostly maintenance risks: the checks are very brittle because they pin exact IR structure, temporary ordering, alignment, call signatures, line-number-derived offload names, and maptype/sizes globals. Legitimate IR cleanup, ABI adjustment, OpenMP runtime API changes, or target/host pointer-size behavior changes could require large synchronized updates.

Study notes: read the repeated pattern once, then compare deltas. The key distinctions are target vs non-target lowering, constructor/destructor/member-function entry wrappers vs `.omp_outlined` loop bodies, and `STI<100>` vs `STI<1000>` size/constant differences.
