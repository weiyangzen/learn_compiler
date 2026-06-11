## `sources/llvm-project/clang/test/OpenMP/task_codegen.cpp`

Partial chunk of a Clang OpenMP codegen test. The visible content is mostly `FileCheck` expectations for generated LLVM IR, not the original C++ bodies. It validates task lowering, task dependency records, task-private mapping, untied task state machines, constructors/destructors, and OpenMP runtime ABI calls.

Important symbols and patterns:
- `@main`: checks allocation of locals, VLA stack save/restore, `S` array construction/destruction, task allocation, captured-struct copies, dependency arrays, and task submission.
- `.omp_task_entry.*`: outlined task entry functions with standard OpenMP task ABI shape `(i32 global_tid, ptr task)` returning `i32`.
- `.omp_task_privates_map.*`: helper functions mapping private storage fields into pointer outputs.
- `_ZN1SC1Ev`, `_ZN1SC2Ev`, `_ZN1SD1Ev`, `_ZN1SD2Ev`: constructor/destructor checks for `struct S`.
- `_ZN2S18taskinitEv`: verifies task emission from a class method/global initialization path.
- `_Z6foobarIvEvv` and outlined parallel region: checks `__kmpc_fork_call`, `single`, task creation, `end_single`, and barrier behavior.
- `_Z19test_omp_all_memoryv`: OpenMP 5.1-oriented dependency checks including `omp_all_memory`-like records visible as `depend_info` entries with base/size `0` and flag `i8 -128`.

Key runtime/intrinsic dependencies visible:
- OpenMP runtime ABI: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_taskyield`, `__kmpc_taskwait`, `__kmpc_alloc`, `__kmpc_free`, `__kmpc_critical`, `__kmpc_end_critical`, `__kmpc_single`, `__kmpc_end_single`, `__kmpc_barrier`, `__kmpc_fork_call`.
- LLVM intrinsics: `llvm.memcpy`, `llvm.stacksave`, `llvm.stackrestore`, `llvm.experimental.noalias.scope.decl`.
- ABI-sensitive structures: `kmp_task_t`, `kmp_task_t_with_privates`, `kmp_depend_info`, captured anonymous structs, and private-storage structs.

Integration role:
- This test locks down Clang’s emitted LLVM IR for OpenMP task constructs across multiple `CHECK` prefixes such as `CHECK2`, `CHECK2-51`, `CHECK3`, and `CHECK4`.
- The checks are ABI-facing: they verify task flag values, task object sizes, private offsets, dependency array contents, alignment, and exact runtime call sequencing.
- The visible chunk compares variants where global thread IDs are reused directly versus reloaded through `__kmpc_global_thread_num`, and where private/local task storage differs.

Risks:
- Highly brittle to intentional IR cleanup, metadata renumbering, task layout changes, alignment changes, or OpenMP runtime ABI evolution.
- Magic dependency flags such as `1`, `3`, `4`, `8`, and `-128` are central to correctness but hard to read without surrounding source/RUN lines.
- The chunk begins and ends mid-check block, so exact source constructs and check-prefix meanings cannot be determined from this excerpt alone.

Study notes:
- Treat `.omp_task_entry.*` as the main map from OpenMP source tasks to runtime-executed outlined functions.
- For untied tasks, watch the `part_id` field and `switch` blocks: these encode resumable task state.
- For dependency lowering, inspect each `kmp_depend_info` triple: base address, byte size, and dependency flag.
- For firstprivate/private lowering, follow `kmp_task_t_with_privates` plus `.omp_task_privates_map.*`; those helpers expose stored private fields to outlined task code.
