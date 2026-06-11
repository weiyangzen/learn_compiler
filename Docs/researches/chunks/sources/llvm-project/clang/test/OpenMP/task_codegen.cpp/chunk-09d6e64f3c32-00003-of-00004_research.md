## `sources/llvm-project/clang/test/OpenMP/task_codegen.cpp`

Purpose: this chunk is a FileCheck-heavy Clang codegen test that verifies LLVM IR emitted for OpenMP task constructs. The visible coverage is centered on task allocation/submission, dependency lowering, untied-task resume state, captured-context copying, task-private mapping, C++ object lifetime around tasks, and special dependency encodings such as “all memory”.

Important symbols/configuration:
- Check prefixes visible here: `CHECK4`, `CHECK3-51`, `CHECK4-51`. They exercise multiple expected IR variants from the same source, likely across different codegen modes/targets encoded elsewhere in the file.
- OpenMP runtime entry points under test: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskyield`, `__kmpc_omp_taskwait`, `__kmpc_critical`, `__kmpc_end_critical`.
- ABI-relevant task/runtime data structures are checked structurally through GEPs and stores: `STRUCT_KMP_TASK_T`, `STRUCT_KMP_TASK_T_WITH_PRIVATES_*`, `STRUCT_KMP_DEPEND_INFO`, `STRUCT__KMP_PRIVATES_T_*`, plus anonymous captured-record structs.
- Outlined task bodies `.omp_task_entry..N` validate task flags, captured-argument layout, resume-part-ID handling for untied tasks, and firstprivate/private materialization via `.omp_task_privates_map*`.
- C++ lifetime helpers `_ZN1SC1Ev`, `_ZN1SC2Ev`, `_ZN1SD1Ev`, `_ZN1SD2Ev`, `_ZN2S18taskinitEv` are checked to ensure constructors/destructors remain correctly threaded through task outlining and global init.
- Dependency encoding is validated by explicit stores into `kmp_depend_info`: address, size, and flag byte. Visible flag values include `1`, `3`, `4`, `8`, and `-128`, so the test is sensitive to exact runtime ABI constants, not just control flow.

Dependencies:
- This file depends on Clang lowering to LLVM IR plus OpenMP runtime ABI contracts; nearly every check is against the exact runtime-call sequence and struct field layout.
- It also depends on LLVM IR intrinsics such as `llvm.memcpy`, `llvm.stacksave`, `llvm.stackrestore`, and `llvm.experimental.noalias.scope.decl`.
- The C++ ABI is part of the surface area here because mangled ctor/dtor/global-init symbols are checked directly.

Integration role:
- This is a regression test for `clang/test/OpenMP`, guarding frontend+CodeGen behavior rather than runtime behavior.
- The chunk verifies that high-level OpenMP task clauses become the right low-level runtime protocol: capture record construction, task allocation flags, dependency array construction for scalars/arrays/VLAs/struct elements, and state-machine lowering for untied tasks.
- The `test_omp_all_memory` portion specifically checks that an “all memory” dependence is lowered as a zero address/zero size record with flag `-128`, alongside ordinary address-based dependence records.

Risks:
- Extremely brittle by design: many checks assert exact IR instruction order, exact struct field offsets, and exact temporary patterns. Legitimate refactors in Clang IR generation or runtime ABI naming can break the test without semantic regressions.
- The repeated `CHECK3-51`/`CHECK4-51` blocks suggest duplicated expectations for different configurations; updating one path without the others is an easy maintenance hazard.
- ABI-sensitive constants in dependence flags are embedded numerically, so any runtime enum/layout churn will require synchronized test updates.
- VLA dependence ranges are computed via pointer arithmetic (`ptrtoaddr`/`ptrtoint`/`sub`); this test will fail if range calculation strategy changes even if the resulting semantics stay equivalent.

Study notes:
- Read the `.omp_task_entry..N` functions as the clearest map from source-level task forms to runtime protocol.
- The `.omp_task_privates_map*` helpers show how task private/firstprivate storage is exposed to outlined bodies.
- The untied-task cases are recognizable by `part_id` loads/stores and `switch`-based resume dispatch.
- The “all memory” checks near `_Z19test_omp_all_memoryv` are a compact reference for how non-address-specific dependencies are encoded in `kmp_depend_info`.
