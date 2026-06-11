## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

Partial view of Clang’s OpenMP runtime code generation implementation. This chunk covers runtime-region modeling, outlined/inlined OpenMP region emission, source-location and thread-id handling, threadprivate support, target/offload entry registration, worksharing/runtime scheduling calls, task/taskloop allocation, dependency/depobj lowering, affinity lowering, reductions, and task reductions.

**Purpose**

This file bridges Clang AST/OpenMP constructs to LLVM IR calls and helper functions for the OpenMP runtime, mostly through `CGOpenMPRuntime` and `llvm::OpenMPIRBuilder`. It emits outlined functions, runtime calls such as `__kmpc_fork_call`, `__kmpc_barrier`, `__kmpc_omp_task_alloc`, reduction helper functions, dependency arrays, task metadata records, and offload metadata.

**Important Symbols And Structures**

- `CGOpenMPRegionInfo` and derived classes model OpenMP captured regions:
  - `CGOpenMPOutlinedRegionInfo` for parallel-like outlined regions.
  - `CGOpenMPTaskOutlinedRegionInfo` for task outlined functions, including untied-task state switching.
  - `CGOpenMPInlinedRegionInfo` for constructs emitted inline.
  - `CGOpenMPTargetRegionInfo` for target regions.
  - `CGOpenMPInnerExprInfo` for expression evaluation inside an OpenMP context.
- `RegionCodeGenTy::operator()` wraps region callbacks with cleanup scope and optional pre/post actions.
- Runtime ABI enums mirror OpenMP runtime constants:
  - `OpenMPLocationFlags`
  - `IdentFieldIndex`
  - `OpenMPSchedType`
  - `KmpTaskTFields`
- `ReductionCodeGen` handles shared/original/private reduction addresses, aggregate initialization, VLA/array-section sizing, cleanup, and user-defined reduction initializers.
- `CommonActionTy` is a generic pre/post runtime-call wrapper used for critical, master, masked, single, ordered, taskgroup, and task-if0 regions.
- Task helpers create implicit record layouts:
  - `.kmp_privates.t`
  - `kmp_task_t`
  - `kmp_task_t_with_privates`
  - `kmp_task_affinity_info_t`
  - `kmp_depend_info`
  - `kmp_taskred_input_t`

**Runtime And Builder Integration**

`CGOpenMPRuntime::CGOpenMPRuntime` initializes `OMPBuilder` with target/device flags, mandatory offload, unified shared memory, default address space, and runtime calling convention. The implementation mixes direct `__kmpc_*` calls with `OpenMPIRBuilder` paths when `LangOpts.OpenMPIRBuilder` is enabled.

Key runtime calls visible here include:

- Thread/location: `__kmpc_global_thread_num`
- Parallel: `__kmpc_fork_call`, `__kmpc_serialized_parallel`, `__kmpc_end_serialized_parallel`
- Synchronization: `__kmpc_barrier`, `__kmpc_cancel_barrier`, `__kmpc_flush`
- Regions: `__kmpc_critical`, `__kmpc_critical_with_hint`, `__kmpc_master`, `__kmpc_single`, `__kmpc_masked`, `__kmpc_ordered`
- Worksharing loops: `__kmpc_for_static_init*`, `__kmpc_for_static_fini`, dispatch init/next/fini helpers
- Tasks: `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_taskloop`, `__kmpc_taskloop_5`
- Threadprivate: `__kmpc_threadprivate_cached`, `__kmpc_threadprivate_register`
- Dependencies/depobj: `__kmpc_alloc`, `__kmpc_free`, `__kmpc_omp_taskwait_deps_51`
- Reductions: `__kmpc_reduce`, `__kmpc_reduce_nowait`, `__kmpc_end_reduce`, `__kmpc_taskred_init`, `__kmpc_taskred_modifier_init`

**Notable Codegen Behavior**

- Thread IDs are cached per function in `OpenMPLocThreadIDMap`, with a synthetic service insertion point when a runtime call must be inserted near allocas.
- `emitUpdateLocation` builds `ident_t` metadata using source filename, function name, line, column, flags, and debug path remapping.
- Parallel outlined functions use `GenerateOpenMPCapturedStmtFunction`; task outlined functions use `GenerateCapturedStmtFunction`.
- Untied tasks are split into numbered parts via a switch on `part_id`; `emitTaskyieldCall` may emit the next untied switch point.
- Target/offload support registers declare-target variables, indirect declare-target functions, vtables for dynamic classes in mapped data, and final offload metadata.
- Task allocation constructs ABI-compatible `kmp_task_t` records and emits proxy entry functions, private mapping functions, destructor callbacks, and task duplication callbacks.
- Dependency lowering supports normal dependencies, iterator-expanded dependencies, `omp_all_memory` via null expressions, and `depobj` by copying stored `kmp_depend_info` arrays.
- Reduction lowering supports simple reductions, runtime reductions, atomic fallback, array-section aggregate reductions, VLA size side channels via artificial threadprivate globals, task reductions, and user-defined reductions.

**Visible Repository-Specific Concern**

This chunk contains a nonstandard-looking `emitPrivateReduction` path and filtering logic in `emitReduction` using `Options.IsPrivateVarReduction`. It creates an internal shared global reduction variable, synchronizes with barriers, performs critical-section combination, broadcasts the final result, then performs another combiner with the original list item.

Potential risks in this visible code:

- `getName({"internal_pivate_", ReductionVarNameStr})` appears to contain a typo: `pivate`.
- `emitPrivateReduction` creates a `GlobalVariable` for reduction state, which may be unsafe or semantically wrong for recursive functions, multiple concurrent teams, nested parallelism, multiple target contexts, or multiple active invocations.
- The sequence uses several barriers and critical regions, which may be expensive and may not match normal OpenMP reduction semantics in all contexts.
- The function emits a final “Combiner with original list item” after broadcasting, which needs careful semantic validation because it may double-combine depending on how `Privates`, `LHSExprs`, and `RHSExprs` are intended.
- `CommonActionTy` can be constructed with null enter callee in reduction paths; its `Enter` method unconditionally calls `EmitRuntimeCall(EnterCallee, ...)`, but these uses appear to rely on only `Exit` being invoked by cleanup. That coupling is subtle.

**Dependencies**

This code depends heavily on Clang CodeGen internals:

- `CodeGenFunction`, `CodeGenModule`, `CGBuilderTy`, `Address`, `LValue`, `RValue`
- AST nodes and OpenMP AST classes: `OMPExecutableDirective`, `OMPTaskDataTy`, `OMPDeclareReductionDecl`, clauses, captured statements, expressions
- LLVM IR APIs: `llvm::Function`, `GlobalVariable`, `BasicBlock`, `SwitchInst`, `PHINode`, `OpenMPIRBuilder`
- OpenMP runtime ABI constants and runtime function IDs from `llvm::omp`

**Study Notes**

- Start with region modeling classes at the top; most later functions assume `CGF.CapturedStmtInfo` carries OpenMP-specific context.
- Follow `emitParallelCall`, `emitTaskCall`, and `emitReduction` as primary examples of how AST-level OpenMP constructs become runtime ABI calls.
- Pay close attention to generated record layouts; field order is ABI-relevant and matches runtime expectations.
- For correctness work, inspect cleanup behavior around `RegionCodeGenTy`, `CommonActionTy`, and `RunCleanupsScope`.
- For reduction work, study both regular runtime reduction and task reduction paths before modifying `emitPrivateReduction`, because they use different helper-function ABIs and initialization/finalization rules.
