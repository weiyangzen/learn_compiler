## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

This chunk implements a large part of Clang OpenMP code generation around task waits/cancellation, target outlining and launching, offload mapping metadata, user-defined mappers, target data regions, declare-target emission, teams clauses, and early `declare simd` vector ABI support.

**Purpose and Integration Role**

The code bridges Clang AST OpenMP directives/clauses to LLVM IR and OpenMP runtime ABI calls. It emits calls such as `__kmpc_omp_taskwait`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_cancel`, `__kmpc_fork_teams`, `__kmpc_push_num_teams`, `__tgt_target_data_*_mapper`, and OpenMPIRBuilder-generated target/kernel/data-region constructs. It also constructs the runtime arrays used by target offloading: base pointers, device pointers, sizes, map flags, mappers, names, and non-contiguous descriptors.

**Important Symbols and Configuration**

- `emitTaskwaitCall`, `emitCancellationPointCall`, `emitCancelCall`: lower task synchronization/cancellation to runtime calls and branch/control-flow exits.
- `emitTargetOutlinedFunction` / `emitTargetOutlinedFunctionHelper`: create target outlined functions, handle `uses_allocators`, target attributes, launch bounds, AMDGPU attributes, and vtable registration.
- `computeMinAndMaxThreadsAndTeams`, `getNumTeamsExprForTargetDirective`, `getNumThreadsExprForTargetDirective`: derive launch bounds from OpenMP clauses and `ompx_attribute` attrs.
- `MappableExprsHandler`: central mapper for OpenMP mappable expressions. It computes mapping entries, attach entries, struct/member combined entries, lambda captures, device pointer/address returns, non-contiguous array section metadata, and user-defined mapper integration.
- `MapCombinedInfoTy`: extends `llvm::OpenMPIRBuilder::MapInfosTy` with expression debug info, mapper declarations, and device pointer declarations.
- `emitOffloadingArraysAndArgs`: delegates array allocation/population to `OpenMPIRBuilder`.
- `emitUserDefinedMapper`, `getOrCreateUserDefinedMapperFunc`: generate mapper functions and recursive mapper calls.
- `emitTargetCall`, `emitTargetCallKernelLaunch`, `emitTargetCallFallback`: orchestrate target launch, host fallback, `if`, `device`, `nowait`, `depend`, dynamic group memory, bare target, and task-based target handling.
- `emitTargetDataCalls`, `emitTargetDataStandAloneCall`: generate target data regions and standalone enter/exit/update calls.
- `emitTargetFunctions`, `emitTargetGlobalVariable`, `registerTargetGlobalVariable`, `emitDeferredTargetDecls`: decide host/device emission for declare-target functions/globals.
- `processRequiresDirective`: records `unified_shared_memory` and default atomic ordering.
- `emitDeclareSimdFunction` plus AArch64 helpers: begins vector-function ABI metadata/mangling support for `declare simd`.

**Dependencies**

This code depends heavily on Clang AST OpenMP classes (`OMPExecutableDirective`, clauses, `CapturedStmt`, mapper declarations), Clang CodeGen (`CodeGenFunction`, `CodeGenModule`, `Address`, `LValue`, cleanup scopes), LLVM IR primitives, `llvm::OpenMPIRBuilder`, OpenMP runtime function IDs, target-specific attribute handlers, and Clang diagnostics/debug info.

**Risks and Sharp Edges**

- Mapping logic is highly stateful. Correctness depends on synchronized sizes/order across `BasePointers`, `Pointers`, `Sizes`, `Types`, `Mappers`, `DevicePtrDecls`, and `NonContigInfo`.
- Attach-pointer ordering relies on `AttachPtrComputationOrderMap.at(...)`; callers must have populated attach info for all compared expressions.
- Semantic comparison in `AttachPtrExprComparator` is intentionally limited; comments note missing equivalences such as `p[10]` vs `*(p + 10)`.
- Non-contiguous array-section handling is complex and appears sensitive to pointer-backed sections, dynamic dimensions, and inferred element sizes.
- `emitCombinedEntry` mutates existing map flags, especially `MEMBER_OF`, `TARGET_PARAM`, `PRESENT`, and `OMPX_HOLD`; ordering bugs would affect runtime ABI behavior.
- Several code paths use `llvm_unreachable` for unsupported directive kinds or allocator cases, so frontend validation must prevent invalid combinations.
- Host fallback for reverse offloading is explicitly marked incorrect with respect to `OMP_TARGET_OFFLOAD`.

**Study Notes**

Read `MappableExprsHandler` as the core of OpenMP target data ABI lowering. The long comment in `generateInfoForComponentList` is the best local guide to how source expressions become runtime map entries. The key conceptual split is: captured variables are handled first, unmapped clause-only items later, then arrays are emitted for runtime consumption. For target execution, `emitTargetCall` builds captured vars, mapping arrays, launch dimensions, device ID, and finally delegates launch emission to `OpenMPIRBuilder.emitKernelLaunch`.
