# Chunk Research: chunk_31fdcd86f57b_0002

Source path: `sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenMP/OpenMPToLLVMIRTranslation.cpp`  
Line range: 6180-8942

## Scope

This chunk is the final large slice of the MLIR OpenMP dialect to LLVM IR translation implementation. It starts at the tail end of the individual map-info helper from the previous chunk, then covers host-side map-info assembly, user-defined mapper emission, target data/enter/exit/update lowering, distribute lowering, target-region lowering for host and device compilation, declare-target amendment, allocation/free operations, groupprivate lowering, the OpenMP dialect LLVM translation interface, and dialect registration.

The code is callback-heavy and delegates most low-level LLVM IR construction to `llvm::OpenMPIRBuilder`, while using `LLVM::ModuleTranslation` as the MLIR-to-LLVM value/function/global mapping state. The visible range contains both host-only paths guarded by `!Config.isTargetDevice()` and device-only paths guarded by `Config.isTargetDevice()`.

## APIs And Entry Points

- Map assembly helpers:
  - `mapParentWithMembers()` builds combined parent/member `MapInfosTy` entries, computes parent spans, handles partial maps, emits `MEMBER_OF` flags, preserves mapper-visible map flags, and optionally segments parent mappings around overlapped members.
  - `processMapWithMembersOf()` handles map clauses with member lists, including the special partial-map single-member fast path.
  - `createAlteredByCaptureMap()` rewrites `MapInfoData` pointers/base pointers according to `omp::VariableCaptureKind` for host-side kernel argument generation.
  - `genMapInfos()` is the central host-side map-info population routine used by target, target data, and user-defined mapper emission.
- Mapper APIs:
  - `getOrCreateUserDefinedMapperFunc()` looks up, registers, or emits LLVM functions for `omp.declare_mapper`.
  - `emitUserDefinedMapper()` converts a mapper region, collects nested map info, and calls `OpenMPIRBuilder::emitUserDefinedMapper()`.
- Directive conversion APIs:
  - `convertOmpTargetData()` lowers `omp.target_data`, `omp.target_enter_data`, `omp.target_exit_data`, and `omp.target_update`.
  - `convertOmpDistribute()` lowers `omp.distribute`, including the special case where a parent `omp.teams` reduction is captured by this distribute operation.
  - `convertOmpTarget()` lowers `omp.target`, builds kernel inputs, default/runtime launch attributes, dependencies, mapper callbacks, body callbacks, and device argument accessors.
- Target metadata and argument helpers:
  - `convertFlagsAttr()` lowers module-level `omp.flags`.
  - `getTargetEntryUniqueInfo()` computes target-entry identity from file/line and parent function name.
  - `handleDeclareTargetMapVar()` rewrites device-side uses of declare-target mapped globals to reference-pointer loads/substitutions.
  - `createDeviceArgumentAccessor()` materializes target kernel argument access on the device, including shared-memory allocation when required.
  - `extractHostEvalClauses()`, `castOrGetParentOfType()`, `extractConstInteger()`, `getTypeByteSize()`, `getReductionDataSize()`, `initTargetDefaultAttrs()`, and `initTargetRuntimeAttrs()` gather clause-derived launch attributes.
  - `getDynGroupprivateFallbackType()` maps MLIR fallback modifiers to LLVM OpenMP runtime enum values.
- Attribute and dialect interface APIs:
  - `convertDeclareTargetAttr()` registers declare-target globals and removes host-only wrapper functions from device modules.
  - `OpenMPDialectLLVMIRTranslationInterface` implements `convertOperation()` and `amendOperation()`, and owns an `ompAllocatedPtrs` map used to pair `omp.allocate_dir` with `omp.allocate_free`.
  - `registerOpenMPDialectTranslation(DialectRegistry&)` and `registerOpenMPDialectTranslation(MLIRContext&)` install the dialect translation interface.
- Memory and groupprivate lowering APIs:
  - `getOmpTargetAlloc()`, `getOmpTargetFree()`, `getAllocationSize()`, `convertTargetAllocMemOp()`, `convertTargetFreeMemOp()`, `convertAllocSharedMemOp()`, `convertFreeSharedMemOp()`, `convertAllocateDirOp()`, `convertAllocateFreeOp()`, and `convertOmpGroupprivate()`.
- Dispatch surface:
  - `OpenMPDialectLLVMIRTranslationInterface::convertOperation()` dispatches most OpenMP operations to helpers defined earlier in the file, no-ops structural/helper ops, lowers the helpers defined in this chunk, and reports unimplemented operations.
  - `OpenMPDialectLLVMIRTranslationInterface::amendOperation()` handles module/operation attributes including `omp.is_target_device`, `omp.is_gpu`, `omp.host_ir_filepath`, `omp.flags`, `omp.version`, `omp.declare_target`, `omp.requires`, and `omp.target_triples`.

## Control Flow

Map-info generation starts in `genMapInfos()`. It first calls `createAlteredByCaptureMap()` to adjust `MapInfoData` for capture semantics, then walks top-level map clauses. Member clauses are skipped until their parent is processed. Parent clauses with members route through `processMapWithMembersOf()`, which either lowers a single partial-map member as an ordinary target parameter or computes a runtime `memberOfFlag`, emits parent entries through `mapParentWithMembers()`, and emits each member through `processIndividualMap()` from the previous chunk.

`mapParentWithMembers()` always emits an initial base entry for the parent. For whole-parent maps, it may emit a second parent/member entry with `MEMBER_OF`, or split the parent into segments around overlapped members. Splitting is skipped for `target update`, `close`, and one-overlap cases. Partial maps derive their low/high address span from first and last mapped members instead of the parent pointer.

User-defined mapper flow is lazy and recursive-safe. `getOrCreateUserDefinedMapperFunc()` first checks `ModuleTranslation`, then the raw LLVM module to handle re-entrant mapper emission for recursive types, and only then calls `emitUserDefinedMapper()`. Mapper emission maps the mapper symbol value to the OpenMPIRBuilder-provided pointer PHI, converts the mapper region, collects map operands, generates nested map info, and forgets the mapper region mapping so it can be reprocessed.

`convertOmpTargetData()` uses a `TypeSwitch` to normalize four operation kinds into `ifCond`, `deviceID`, runtime function, map variables, use-device variables, and nowait state. It collects map data, supplies map-info and mapper callbacks to `OpenMPIRBuilder::createTargetData()`, and for `omp.target_data` also supplies a body callback. The body callback has separate `Priv`, `DupNoPriv`, and `NoPriv` paths to map `use_device_addr` and `use_device_ptr` block arguments either through device pointer info or through host fallback base pointers before inlining the data region.

`convertOmpDistribute()` optionally initializes reductions from an enclosing `omp.teams` when this distribute op captures the teams reduction. Its body callback pushes an allocation stack frame, allocates/initializes/copies private variables, converts the distribute region, applies a workshare loop unless the nested wrapper is already an `omp.wsloop`, cleans private variables, and after `createDistribute()` performs teams reduction cleanup if needed.

`convertOmpTarget()` is the main target-region control flow. It saves debug location for the outlined function, determines host/device and GPU modes, records map block arguments for privatized variables that need mapping, builds a target body callback, computes a unique target entry, collects map data, builds map-info and mapper callbacks, computes default and runtime kernel attributes, builds kernel inputs from non-constant host-evaluated operands and non-declare-target/non-member/non-attach map values, builds dependency data, and calls `OpenMPIRBuilder::createTarget()`. After target creation it frees dependency arrays and, in device compilation, rewrites declare-target map-variable uses in the outlined function.

`convertOperation()` first rejects host-only operations that appear in a device module outside a target region, then manages the loop-info stack for outer loop wrappers and taskloop context/wrapper exceptions. It uses a large `TypeSwitch` to dispatch to conversion helpers, including many helpers defined in earlier chunks. Structural operations such as `omp.yield`, `omp.terminator`, `omp.declare_mapper`, `omp.declare_reduction`, and map/bounds/private helper ops intentionally return success without direct lowering.

## State And Data Effects

- `combinedInfo` / `combinedInfos` vectors are appended in lock-step: base pointers, pointers, sizes, map types, names, device pointer kinds, and mapper operation pointers. Several helpers assume these vectors remain index-aligned.
- `MapInfoData` is mutated locally by `createAlteredByCaptureMap()`: `Pointers` and sometimes `BasePointers` are replaced with loads, GEPs, temporary allocas, or by-copy pointer values. This intentionally avoids modifying the global `ModuleTranslation` mapping.
- `ModuleTranslation` mappings are updated for mapper symbol values and blocks, target/data region block arguments, use-device block arguments, host-eval block arguments, allocator results, target allocation results, shared allocation results, and groupprivate results. Mapper emission also calls `forgetMapping()` on the mapper region after use.
- OpenMPIRBuilder config state is amended by attributes: target-device mode, GPU mode, target triples, `requires` flags, OpenMP module flags, offload metadata, and runtime global flags.
- `TargetDataInfo` and target kernel attribute structs carry mutable lowering state such as `HasMapper`, `HasNoWait`, `DevicePtrInfoMap`, launch thread/team bounds, execution flags, reduction data size, loop trip count, device ID, and dynamic groupprivate fallback.
- `convertDeclareTargetAttr()` mutates the LLVM module by deleting certain host-only wrapper functions in target-device modules, registering declare-target globals in OpenMP metadata, and creating device reference globals for link/non-`to` or unified-shared-memory cases.
- Device-side declare-target handling may convert constant users into instructions, insert loads before current users, and replace uses of original mapped values inside the outlined kernel function.
- Allocation conversion emits runtime calls and stores per-interface allocation state:
  - `omp.target_alloc_mem` lowers to `omp_target_alloc(size, device)` and maps the result as an `i64` pointer integer.
  - `omp.target_free_mem` lowers to `omp_target_free(ptr, device)` after `inttoptr`.
  - `omp.allocate_dir` emits `__kmpc_alloc` or aligned allocation and records returned pointers in `ompAllocatedPtrs`.
  - `omp.allocate_free` looks up those pointers and emits frees in reverse variable order.
  - `omp.alloc_shared_mem` and `omp.free_shared_mem` use OpenMPIRBuilder shared-memory allocation/free helpers.
- `convertOmpGroupprivate()` maps a symbol result to either a new target shared-address-space LLVM global on AMDGCN/NVPTX devices or the original global. Host allocation is currently warned and ignored.

## Dependencies

- Earlier chunk-local dependencies include `processIndividualMap()`, `collectMapDataFromMapOperands()`, `MapInfoData`, `MapInfosTy`, `checkIfPointerMap()`, `calculateBoundsOffset()`, `getMapDataMemberIdx()`, `getFirstOrLastMappedMemberPtr()`, `getOverlappedMembers()`, `sortMapIndices()`, `findAllocInsertPoints()`, `handleError()`, `inlineConvertOmpRegions()`, `convertOmpOpRegions()`, private-variable helpers, reduction helpers, dependency builders, declare-target classification helpers, and allocator type lookup helpers.
- Most IR construction is delegated to LLVM OpenMPIRBuilder APIs: `createTargetData()`, `createTarget()`, `createDistribute()`, `emitUserDefinedMapper()`, `getMemberOfFlag()`, `setCorrectMemberOfFlag()`, `createMappingInformation()`, `createBarrier()`, `createFlush()`, `createTaskyield()`, target-entry metadata helpers, target global registration, declare-target reference creation, OpenMP allocator/free helpers, shared-memory helpers, and canonical-loop trip-count calculation.
- MLIR operation interfaces and dialect APIs are central: `omp::TargetOp`, target data/enter/exit/update ops, `omp::DistributeOp`, `omp::DeclareMapperOp`, `omp::DeclareMapperInfoOp`, `omp::DeclareTargetAttr`, `omp::FlagsAttr`, `omp::BlockArgOpenMPOpInterface`, `omp::OffloadModuleInterface`, `omp::PrivateClauseOp`, `LLVM::GlobalOp`, `LLVM::LLVMFuncOp`, `LLVM::ConstantOp`, `FunctionOpInterface`, `SymbolTable`, `DataLayout`, and the LLVM dialect translation interface.
- LLVM IR and support dependencies include `llvm::IRBuilderBase`, `llvm::Function`, `llvm::Value`, `llvm::Argument`, `llvm::BasicBlock`, `llvm::OpenMPIRBuilderConfig`, `llvm::TargetRegionEntryInfo`, `llvm::omp::*` mapping/runtime enums, `llvm::Triple`, NVPTX/AMDGPU address-space constants, `llvm::MDBuilder`, `llvm::DataLayout`, `llvm::Expected`, and `llvm::Error`.
- `convertOperation()` dispatches to many helpers defined outside this chunk, including parallel, masked, master, critical, ordered, workshare loop, SIMD, atomic, cancellation, sections, scope, single, teams, task, taskloop, taskgroup, taskwait, threadprivate, loop nest, canonical loop, unroll, tile, and fuse conversion routines.

## Risks And Invariants

- Host-only map-info helpers assert non-target-device mode. Calling `genMapInfos()`, mapper emission, or target-data lowering in device mode would violate assumptions about runtime map arrays and host-side argument preparation.
- The `MapInfosTy` vectors must stay exactly aligned. Any append path that forgets one vector, including the implicit dynamic-pointer entry in `convertOmpTarget()`, can corrupt runtime map descriptors.
- Parent/member mapping is sensitive to map flags and pointer arithmetic. Incorrect preservation of `TO`, `FROM`, `ALWAYS`, `CLOSE`, `PRESENT`, `OMPX_HOLD`, `IMPLICIT`, `RETURN_PARAM`, or `TARGET_PARAM` changes runtime copy, mapper, and kernel-argument behavior.
- Segmenting overlapped parent members assumes sorted member indices and valid address ordering. Ref-pointee maps need special type handling because `BaseType` may describe the pointer storage rather than the member object.
- Mapper recursion handling depends on registering an existing LLVM function if it appears before `ModuleTranslation` knows about it. Removing that path can break recursive user-defined mapper emission.
- Several callbacks capture mutable `combinedInfo`/`combinedInfos` by reference. Reuse across callback invocations relies on OpenMPIRBuilder calling conventions and on mapper callbacks indexing into the same generated map-info arrays.
- `convertOmpTargetData()` has different region-generation paths depending on `DevicePtrInfoMap`. Missing use-device mappings in host fallback mode would produce later `lookupValue` failures.
- Target launch attributes distinguish compile-time defaults from host runtime values. `initTargetDefaultAttrs()` must run before outlined function creation; `initTargetRuntimeAttrs()` is host-only and must run after body generation has made host-eval values available.
- `initTargetRuntimeAttrs()` multiplies collapsed loop trip counts with `HasNUW=true`; the code explicitly notes overflow is not diagnosed.
- Kernel input construction deliberately skips declare-target values, attach maps, and member maps. The TODO notes unresolved behavior for explicitly passed members used in the target region.
- Device argument accessor lowering assumes every input has a matching map-info entry and block argument; unsupported `This` and `VLAType` capture kinds assert rather than reporting a recoverable MLIR error.
- Declare-target device rewriting walks and mutates LLVM users. It snapshots users first to avoid iterator invalidation and restricts replacements to the outlined function; mistakes here can rewrite host/global uses incorrectly or miss constant-expression users.
- `convertDeclareTargetAttr()` deletes LLVM functions and clears the builder insertion point. Any caller assuming the previous insertion point survives attribute amendment would be unsafe.
- `ompAllocatedPtrs` is interface-instance mutable state keyed only by MLIR `Value`. `omp.allocate_free` must be translated after the matching `omp.allocate_dir` in the same translation interface lifetime; otherwise it emits an error.
- `convertOmpGroupprivate()` only supports shared address spaces for AMDGCN and NVPTX target triples. Other device targets fail explicitly, and host groupprivate allocation is currently a warning plus original-global fallback.
- `convertOperation()` pushes loop-info stack frames before dispatch and pops only after the `TypeSwitch` completes. If future changes introduce early returns between push and pop, stack balance can break.

## Unresolved Cross-Chunk References

- Line 6180 closes logic from the previous chunk, likely the end of `processIndividualMap()`. The full individual-map flag, size, mapper, and pointer behavior must be read from the preceding chunk.
- Definitions for `MapInfoData`, `MapInfosTy`, map collection, map-member helpers, bound-offset calculation, private-variable lifecycle, reductions, dependency building, declare-target classification, and most operation conversion helpers are outside this range.
- Many operations dispatched by `convertOperation()` are only referenced here. Their real lowering behavior is defined earlier in the same source file and must be merged from other chunk reports.
- The exact semantics of `OpenMPIRBuilder::createTarget()`, `createTargetData()`, `emitUserDefinedMapper()`, mapper callbacks, dynamic groupprivate arguments, and target kernel attribute structs are external to this file in LLVM support libraries.
- The MLIR passes that create `MapInfoOp` shapes, host-eval operands, mapped private variables, `private_maps`, and target wrapper functions are outside this chunk. Several invariants in this code depend on those passes having prepared consistent operands and block arguments.
- Runtime ABI details for `omp_target_alloc`, `omp_target_free`, target data mapper runtime functions, `__kmpc_alloc`, `__kmpc_free`, and OpenMP offload mapping flags are referenced but not defined locally.
- Device-specific shared-memory behavior depends on AMDGCN/NVPTX address-space definitions and OpenMPIRBuilder shared allocation helpers outside this chunk.
