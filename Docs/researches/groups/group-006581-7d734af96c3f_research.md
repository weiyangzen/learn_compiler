## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.cpp`
- Purpose: legacy `ModulePass` plus new-PM wrapper backend pass that rewrites LLVM IR into SPIR-V-specific intrinsics, preserving high-level information that GlobalISel/IRTranslator would otherwise lose: aggregate constants/undefs, typed pointer intent, names, decorations, global initializers, loop controls, and some builtin semantics.
- Core state/symbols: `SPIRVEmitIntrinsics` owns per-module/per-function inference state such as `AggrConsts`, `AggrConstTypes`, `AggrStores`, `TodoType`, `TypeValidated`, `FDeclPtrTys`, `Named`, and `GVUsers`. The hidden flag `spirv-emit-op-names` controls broader `OpName` emission.
- Main mechanics:
  - Prepasses normalize awkward IR: `preprocessUndefs`, `preprocessCompositeConstants`, `simplifyNullAddrSpaceCasts`, `preprocessBoolVectorBitcasts`, zero-length-array GEP simplification, masked gather/scatter conversion, FP fast-math default constant seeding.
  - Type recovery is central: `deduceElementType*`, `deduceNestedTypeHelper`, `reconstructType`, and `deduceOperandElementType` try to recover pointee/composite structure from uses, defs, function calls, builtin demangling, and metadata. Unresolved pointers temporarily fall back to `i8` via `TodoType`.
  - IR rewriting replaces ordinary ops with SPIR-V intrinsics such as `spv_gep`, `spv_bitcast`, `spv_insertv`, `spv_extractv`, `spv_load/store`, `spv_alloca`, `spv_cmpxchg`, `spv_switch`, `spv_inline_asm`, `spv_unreachable`, plus `spv_assign_type`, `spv_assign_ptr_type`, `spv_assign_name`, decoration intrinsics, and constant tracking.
- Dependencies/integration: tightly coupled to `SPIRVGlobalRegistry`, `SPIRVSubtarget`, builtin demangling/parsing helpers, LLVM IR pattern matching, loop metadata, target lowering flags, and SPIR-V extension availability. It bridges frontend-ish LLVM IR and later SPIR-V GMIR selection by encoding otherwise-lost semantics as intrinsics and metadata.
- Extension/configuration gates: many transforms are conditional on target capabilities, including `SPV_INTEL_variable_length_array`, `SPV_INTEL_function_pointers`, `SPV_INTEL_masked_gather_scatter`, `SPV_INTEL_memory_access_aliasing`, `SPV_INTEL_unstructured_loop_controls`, `SPV_KHR_abort`, and `SPV_KHR_float_controls2`.
- Risks:
  - Type deduction is heuristic and explicitly incomplete in places; several `FIXME`/`TODO` comments admit unreliable GEP type recovery and deferred postprocessing.
  - The pass mutates instruction/result types (`PHI`, `spv_extractv`, aggregate lowering to `i32`) to satisfy current IRTranslator limits; this is fragile and backend-specific.
  - Global initializer emission is distributed per function using `GlobalVariableUsers` and “first definition” fallback, which is subtle and worth checking for odd modules.
  - Pointer-cast/type-assign insertion tries to reuse/update existing intrinsics; incorrect reuse could propagate stale pointee types across users.
- Study notes: read `runOnModule` then `runOnFunction` first; most behavior becomes clear from the three phases inside a function: preprocess, forward type annotation, backward operand repair, then visitor-based instruction replacement.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.h`
- Purpose: small public declaration for the new pass-manager entry point `SPIRVEmitIntrinsicsPass`.
- Important symbols: stores `const SPIRVTargetMachine &TM`; exposes `run(Module &, ModuleAnalysisManager &)`.
- Integration role: adapter layer only. The implementation delegates to the legacy `SPIRVEmitIntrinsics` module pass in the `.cpp`, so this header is what other SPIR-V target code includes to schedule the pass in new-PM pipelines.
- Dependencies: only `llvm/IR/PassManager.h` plus forward declaration of `SPIRVTargetMachine`.
- Risks/study notes: almost no logic here; the real behavior lives in the `.cpp`. The main thing to note is that pass construction requires target-machine context, so this is not a purely target-agnostic IR pass.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVFrameLowering.h`
- Purpose: minimal `TargetFrameLowering` implementation for SPIR-V, reflecting that this backend does not materialize a conventional stack frame or prologue/epilogue sequence.
- Important symbols/configuration: `SPIRVFrameLowering` passes `StackGrowsDown`, `Align(8)`, and local area offset `0` to the base class; overrides `emitPrologue`, `emitEpilogue` as no-ops and `hasFPImpl` as `false`.
- Integration role: satisfies target interface requirements for codegen even though SPIR-V uses virtual registers and avoids explicit frame management.
- Dependencies: `TargetFrameLowering`, `Alignment`, forward-declared `SPIRVSubtarget`.
- Risks/study notes: this simplicity is intentional but means any future SPIR-V feature that genuinely needs stack-like lowering or frame-pointer semantics would require revisiting assumptions here.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.cpp`
- Purpose: implementation of the SPIR-V global/type registry that preserves and materializes SPIR-V type, constant, decoration, and global-object information after LLVM IR lowering. It is the backend’s canonical mapping between LLVM types/values and SPIR-V type/constant instructions and virtual registers.
- Core responsibilities:
  - Type creation/cache: `getOrCreateSPIRVType`, `createSPIRVType`, `restOfCreateSPIRVType`, `getOpType*` helpers build `OpType*` instructions for scalars, vectors, arrays, structs, pointers, images, samplers, pipes, cooperative matrices, opaque/unknown types, and function types.
  - Constant creation/cache: `getOrCreateConstInt/FP/Vector/...`, `buildConstantInt/FP`, `getOrCreateUndef`, `getOrCreateConstNullPtr`, `buildConstantSampler`.
  - Register/type bookkeeping: `assignSPIRVTypeToVReg`, `VRegToTypeMap`, `SPIRVToLLVMType`, duplicate tracking, pointer storage-class handling, and invalidation when machine instructions disappear.
  - IR-side semantic helpers: `buildAssignType`, `buildAssignPtr`, `updateAssignType`, `replaceAllUsesWith`, plus aliasing/layout decoration emitters.
- Important behavior/configuration:
  - Integer widths are normalized by `adjustOpTypeIntWidth`; sub-byte and non-power-of-two widths require specific extensions like `SPV_INTEL_int4` or `SPV_ALTERA_arbitrary_precision_integers`.
  - Layout-sensitive storage classes are recognized by `storageClassRequiresExplictLayout`, driving struct member offsets and array stride decoration emission.
  - Pointer types default to `i8` pointees when the LLVM side is untyped or unsupported, matching the emit-intrinsics pass’s fallback strategy.
  - Function-entry insertion is carefully centralized in `createConstOrTypeAtFunctionEntry`, which preserves required SPIR-V ordering and continued-instruction adjacency.
- Dependencies/integration: heavily depends on `SPIRVSubtarget`, `SPIRVInstrInfo`, `SPIRVUtils`, LLVM `MachineIRBuilder`/GlobalISel APIs, data layout, builtin lowering, and the IR pass above. `SPIRVEmitIntrinsics` populates deduced type metadata; this registry turns that into stable SPIR-V machine-level objects.
- Risks:
  - Type uniqueness and caching are subtle; several helpers adjust LLVM types purely to keep duplicate tracking consistent with SPIR-V canonicalization.
  - Pointer/layout correctness is storage-class-sensitive; explicit-layout vs non-layout caching mismatches would be dangerous.
  - `invalidateMachineInstr` documents intentionally stale mappings in some cases, which is pragmatic but brittle if later passes query dead/outdated registers.
  - Some special cases are vendor/extension specific, including AMD runtime-array sentinel sizing, masked gather/scatter pointer vectors, and Intel continued instructions.
- Study notes: start from `getOrCreateSPIRVType` and `createConstOrTypeAtFunctionEntry`; those two routines explain most of the registry’s architecture. Then read `buildGlobalVariable`, `buildAssignPtr`, and layout-decoration helpers to understand how IR annotations become final SPIR-V declarations.
