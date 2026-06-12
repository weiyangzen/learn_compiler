# Chunk Research: chunk_11a9c27ded0c_0001

Source path: `sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenMP/OpenMPToLLVMIRTranslation.cpp`  
Line range: 1-6179

## Scope and Purpose

This chunk is the first 6179 lines of MLIR's OpenMP dialect to LLVM IR translation implementation. It sets up the translation helper machinery and implements most host-side OpenMP construct lowerings through `llvm::OpenMPIRBuilder`, including region conversion, alloca insertion tracking, reductions, privatization, tasks, taskloops, worksharing loops, canonical loop transformations, SIMD, atomics, cancellation, threadprivate, declare-target reference handling, and the first portion of target/offload map-data assembly.

The chunk starts with the translation-unit includes and local helper types. It ends inside the target map-data subsystem immediately after `processIndividualMap`; the later parent/member map combination functions and the actual target-region translators continue after this chunk.

## APIs and Entry Points

The externally visible translation interface is not defined in this range, but this chunk provides the static implementation routines that later dispatch code calls:

- Common helpers: `convertToScheduleKind`, `checkImplementationStatus`, `handleError`, `findAllocInsertPoints`, `findCurrentLoopInfo`, `convertOmpOpRegions`, and `inlineConvertOmpRegions`.
- Region constructs: `convertOmpMasked`, `convertOmpMaster`, `convertOmpCritical`, `convertOmpOrdered`, `convertOmpOrderedRegion`, `convertOmpSections`, `convertOmpScope`, `convertOmpSingle`, `convertOmpTeams`, and `convertOmpParallel`.
- Reduction/private-data helpers: `PrivateVarsInfo`, `collectReductionDecls`, reduction generator factories, `allocReductionVars`, `initReductionVars`, `createReductionsAndCleanup`, `allocatePrivateVars`, `initPrivateVars`, `copyFirstPrivateVars`, and `cleanupPrivateVars`.
- Task helpers and translators: `TaskContextStructManager`, `IteratorInfo`, affinity/depend builder helpers, `convertOmpTaskOp`, `convertOmpTaskloopWrapperOp`, `computeTaskloopBounds`, `convertOmpTaskloopContextOp`, `convertOmpTaskgroupOp`, and `convertOmpTaskwaitOp`.
- Loop/SIMD translators: `convertOmpWsloop`, `convertOmpLoopNest`, `convertOmpCanonicalLoopOp`, `applyUnrollHeuristic`, `applyTile`, `applyFuse`, and `convertOmpSimd`.
- Atomic/cancellation/threadprivate translators: `convertOmpAtomicRead`, `convertOmpAtomicWrite`, `convertOmpAtomicUpdate`, `convertOmpAtomicCapture`, `convertOmpAtomicCompare`, `convertOmpCancel`, `convertOmpCancellationPoint`, and `convertOmpThreadprivate`.
- Target/offload helpers begun here: declare-target conversion helpers, `MapInfosTy`, `MapInfoData`, `TargetDirectiveEnumTy`, `getSizeInBytes`, `convertClauseMapFlags`, `collectMapDataFromMapOperands`, member sorting/overlap helpers, `calculateBoundsOffset`, `checkIfPointerMap`, and `processIndividualMap`.

The local stack-frame classes `OpenMPAllocStackFrame` and `OpenMPLoopInfoStackFrame` extend `ModuleTranslation` state so nested callbacks can recover an alloca insertion point, deallocation blocks, and the current canonical loop information.

## Control Flow

The main control-flow pattern is callback-driven lowering through `llvm::OpenMPIRBuilder`. Each construct translator validates unsupported clauses, gathers LLVM operands from `LLVM::ModuleTranslation`, builds one or more callbacks that translate MLIR regions at OpenMPIRBuilder-selected insertion points, calls an OpenMPIRBuilder creation/apply method, handles any `llvm::Error`, and restores the returned insertion point into the shared LLVM IR builder.

Region conversion has two paths. `convertOmpOpRegions` creates LLVM basic blocks for each MLIR block, creates a continuation block, retargets the source terminator to the region entry, converts blocks in dominance order, replaces `omp.terminator` and `omp.yield` terminators with branches to the continuation, wires yielded values into PHIs, connects PHI nodes, and forgets temporary mappings. `inlineConvertOmpRegions` either inlines a single-block region into the current block or delegates to `convertOmpOpRegions`; this is used heavily for reduction/private init, copy, cleanup, and atomic update regions.

Reduction control flow is split into allocation, initialization, runtime reduction, and cleanup. Allocation uses `allocReductionVars` at an alloca insertion point, possibly using shared device memory in shared-device contexts. Initialization inlines `omp.declare_reduction` initializer regions into a dedicated `omp.reduction.init` block. Runtime combination uses OpenMPIRBuilder reduction callbacks generated from declare-reduction combiner, atomic, and data-pointer regions. Cleanup inlines cleanup regions and frees shared allocations when needed.

Private variable control flow is similar but follows `omp.private` regions. `allocatePrivateVars` splits the alloca block, allocates storage, and records LLVM private values. `initPrivateVars` inlines init regions and maps construct block arguments. `copyFirstPrivateVars` creates a copy block for firstprivate copy regions and optionally emits a barrier unless the operation is statically known to be inside a single-thread construct. `cleanupPrivateVars` inlines dealloc regions and releases OpenMP shared allocations.

Task and taskloop lowering creates explicit pre-task basic blocks for private init/copy work before calling OpenMPIRBuilder task APIs. Task bodies receive callbacks that remap private block arguments, translate the task region, run cleanup, and free a heap-allocated task context structure. Taskloop lowering additionally computes taskloop bounds, handles collapsed-loop trip counts, may duplicate the task context structure through a task duplication callback, and connects cancellation finalization branches.

Loop lowering depends on a separate `omp.loop_nest` conversion. `convertOmpLoopNest` builds canonical loops with OpenMPIRBuilder, optionally tiles and collapses them, then stores the resulting `CanonicalLoopInfo` on `OpenMPLoopInfoStackFrame` for wrapper operations such as `omp.wsloop`, `omp.simd`, and taskloop handling. `convertOmpWsloop` and `convertOmpSimd` translate their regions first, recover the current canonical loop, then apply worksharing or SIMD transformations. Linear clause handling injects additional loads/stores and, for worksharing loops, splits exit blocks to finalize only on the last logical iteration.

Atomic lowering chooses between direct OpenMPIRBuilder atomic helpers and custom pattern extraction. Read/write are direct. Update/capture inspect simple binary update regions to use `atomicrmw` where possible, otherwise pass a region-conversion callback for compare-exchange style lowering. Atomic compare parses ICmp/FCmp/select patterns, supports a special complex-number aggregate path by bitcasting aggregate values through aligned allocas, and otherwise calls `createAtomicCompare`.

The target/offload portion in this chunk is data-preparation only. It traces map operands and use-device clauses into parallel arrays of base pointers, pointers, sizes, map flags, names, mapper ops, device-pointer metadata, and declare-target/member flags. `processIndividualMap` then translates one `MapInfoData` entry into an OpenMPIRBuilder `MapInfosTy` entry, applying target-param, literal, member-of, pointer-and-object, and declare-target rules.

## State and Data Model

Persistent translation state lives mostly in `LLVM::ModuleTranslation` mappings from MLIR values, blocks, globals, and OpenMP loop handles to LLVM values, blocks, globals, and `CanonicalLoopInfo` objects. This chunk repeatedly maps region arguments just before converting callbacks and then forgets region mappings after temporary reuse.

`OpenMPAllocStackFrame` stores an alloca insertion point plus deallocation blocks for nested outlined constructs. `findAllocInsertPoints` either reuses a compatible stacked insertion point, creates a new entry continuation block if the current insertion point is the function entry, or falls back to the current function entry block. `OpenMPLoopInfoStackFrame` stores the currently translated collapsed canonical loop so loop-wrapper constructs can apply scheduling/SIMD/runtime transformations later.

`LinearClauseProcessor` owns vectors for original linear variables, precondition allocas, loop-body temporaries, steps, LLVM types, and finalization blocks. Its state spans setup before loop transformation, per-body updates, and final stores after last iteration or SIMD completion.

`PrivateVarsInfo` records construct block arguments, MLIR private variables, LLVM private allocations, and referenced `omp.private` declarations. Reduction state is carried through vectors of declare-reduction ops, private reduction variables, by-reference flags, reduction-variable maps, deferred stores, and owning callback functions.

`TaskContextStructManager` builds a heap-allocated LLVM struct for task/private values that must be captured before asynchronous task execution. It records member types, GEPs, and the struct pointer, and is reused for taskloop duplication.

`IteratorInfo` lowers `omp.iterator` bounds into i64 lower/upper/step/trip vectors plus a total trip count. It is reused for iterated affinity and dependency clauses by reconstructing physical iteration variables from a linear induction variable.

`MapInfoData` extends `OpenMPIRBuilder::MapInfosTy` with side arrays: declare-target status, member status, map/use-device origin, original LLVM value, source `omp.map_info` op, base LLVM type, and mapper op references. Correctness depends on these arrays staying index-aligned.

## Dependencies

This chunk depends on MLIR OpenMP, LLVM dialect, side-effect, data layout, symbol table, and module translation APIs. It also depends directly on LLVM IR construction (`IRBuilder`, `BasicBlock`, `PHINode`, `AllocaInst`, atomics, datalayout), `llvm::OpenMPIRBuilder`, OpenMP enum constants, offload entry management, virtual file system support for unique declare-target names, and target address-space utilities included at the top.

The code assumes OpenMP dialect verifiers and earlier lowering have established structural invariants: required symbol references resolve, region terminators have expected operands, loop wrappers contain loop nests, task depend/affinity iterated operands originate from `omp.iterator`, map operands originate from `omp.map_info`, and many clause arrays have matching lengths. Many violations are guarded by `assert` rather than recoverable diagnostics.

Cross-component dependencies include `OpenMPCommon.h` helpers such as `splitBB`, OpenMP dialect utility functions such as `opInSharedDeviceContext` and `allocaUsesRequireSharedMem`, `LLVM::createMappingInformation`, `LLVM::ModuleTranslation` lookup/map/forget APIs, and OpenMPIRBuilder runtime entry point generation. The target/offload helpers are designed to feed later `convertOmpTarget*` routines outside this chunk.

## Risks and Edge Cases

Error propagation is split between MLIR `LogicalResult` and LLVM `Error`. The custom `PreviouslyReportedError` prevents duplicate diagnostics, but callback code must consistently wrap already-emitted MLIR failures with it. A missed conversion path can either duplicate errors or lose useful detail.

Insertion-point management is fragile. Many helpers split blocks, remove and reinsert terminators, set insertion before terminators, and temporarily save/restore builder state. Incorrect restoration can put generated IR after a terminator, in the wrong outlined function, or at an alloca point from an unrelated function. `findAllocInsertPoints` has an explicit guard against reusing stacked insertion points across different outlined functions, but nested outlining remains a high-risk area.

Region mapping lifetime is critical. Inlined regions are intentionally forgotten so declarations can be reused for multiple variables. Failing to forget mappings can reuse stale LLVM values; forgetting too much can break later lookups. Atomic update/capture callbacks map the same MLIR block into OpenMPIRBuilder-generated blocks and therefore rely on the callback being structurally isolated.

Several paths use assertions for verifier-guaranteed invariants: reduction/byref array lengths, privatizer and mapper symbol lookup, loop/task wrapper shapes, `omp.yield` arity, block argument types, pointer assumptions, and current loop info presence. Malformed IR or frontend changes can become crashes rather than diagnostics.

Reduction and privatization support has multiple TODOs and compatibility paths. By-reference reductions still have a legacy allocation path when no alloc region exists. Some clauses are deliberately rejected in `checkImplementationStatus`, including many allocate/private/reduction variants on selected constructs, multi-dimensional num_threads/num_teams/thread_limit, task dependencies in unsupported places, target `ompx_bare`, target in-reduction, and dynamic groupprivate.

Task private capture is sensitive to lifetime. Values that read from mold are copied into a heap task context before scheduling; values that do not are allocated inside the task callback. The code contains special handling for Fortran character boxes passed by value. Mistakes in this split can create dangling stack captures, double cleanup, or type mismatches in outlined task functions.

Task dependencies and affinity with iterators allocate runtime arrays dynamically. Depend arrays are heap allocated and freed after `createTask`; iterator loops fill arrays by reconstructing physical IVs from a linear IV. The iterator trip-count formula assumes inclusive upper bounds and positive steps in `IteratorInfo`.

Loop transformations assume OpenMPIRBuilder canonical-loop semantics. `convertOmpLoopNest` explicitly notes a positive-step, signed-integer assumption. Collapsed taskloop bound prediction performs custom absolute/round-up math that must stay consistent with OpenMPIRBuilder's later collapse logic.

Linear clause handling rewrites LLVM users by substring matching basic-block names such as `omp.loop_nest.region`, `omp.ordered.region`, and `omp_region.finalize`. This is brittle if OpenMPIRBuilder block naming changes or if unrelated blocks contain matching substrings.

Atomic compare pattern extraction is complex. It pre-translates non-pattern ops only when operands are mapped, then materializes expected and desired values by lookup or a limited load fallback. Unsupported comparison predicates produce diagnostics, but unusual valid frontend patterns may fail extraction. The complex aggregate path creates integer cmpxchg over aggregate storage and manually emits a flush for release-like orderings.

Target map-data handling is index-heavy and flag-heavy. `MapInfoData` side arrays must stay synchronized, sizes depend on bounds and data layout, declare-target link/to handling may substitute reference pointers, and member/pointer/attach flags have multiple special cases. The chunk includes TODOs around nested record members, Fortran column-major assumptions, C++ frontend support, and map semantics for descriptors and pointer members.

## Unresolved Cross-Chunk References

- The actual `OpenMPDialectLLVMIRTranslationInterface` class and `convertOperation` dispatcher are after line 6179, so this chunk does not show which translators are selected for each op.
- Target/offload lowering is incomplete here. `processIndividualMap` is the last complete helper in the range; parent/member map combination, altered-by-capture handling, `genMapInfos`, `convertOmpTargetData`, `convertOmpDistribute`, `convertOmpTarget`, declare-target attribute emission, and groupprivate/allocate/free translation continue later.
- `mapParentWithMembers` begins after this chunk and is needed to understand how `getOverlappedMembers`, `getFirstOrLastMappedMemberPtr`, `calculateBoundsOffset`, and `processIndividualMap` are composed for aggregate/member mappings.
- Device argument accessor generation, kernel launch argument packing, target execution-mode handling, and target entry metadata are outside this range.
- The final registration functions that attach this translation to MLIR contexts are outside this range.
