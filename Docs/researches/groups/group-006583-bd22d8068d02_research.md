## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.cpp`
- Purpose: module pass that rewrites `llvm.spv.resource.handlefromimplicitbinding` and `...counterhandlefromimplicitbinding` into explicit binding intrinsics, assigning concrete binding numbers per descriptor set.
- Important symbols: `SPIRVLegalizeImplicitBindingImpl`, `BindingInfoCollector`, `UsedBindings` (`std::vector<BitVector>` indexed by descriptor set), `ImplicitBindingCalls` sorted by `getOrderId`, `verifyUniqueOrderIdPerResource`, and the two replacers `replaceResourceHandleCall` / `replaceCounterHandleCall`.
- Dependencies/integration: operates on LLVM IR `CallInst`s, uses SPIR-V intrinsics from `IntrinsicsSPIRV.h`, exposes both new-PM (`SPIRVLegalizeImplicitBinding::run`) and legacy `ModulePass` entrypoints, and creates replacement declarations via `Intrinsic::getOrInsertDeclaration`.
- Behavior notes: existing explicit bindings are collected first; new bindings are allocated from the first unset bit per descriptor set; calls with the same order ID reuse the same binding number.
- Risks/study notes: validation only checks same-order-ID calls have the same descriptor set, not stronger uniqueness invariants; many arguments are assumed to be `ConstantInt`; `lastOrderId`/`lastBindingNumber` use `uint32_t = -1` sentinel style; counter/resource intrinsic argument layouts differ and are easy to mix up.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.h`
- Purpose: declares the new-pass-manager wrapper `SPIRVLegalizeImplicitBinding`.
- Important symbols: `class SPIRVLegalizeImplicitBinding : OptionalPassInfoMixin<...>` with `run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: only depends on `llvm/IR/PassManager.h`; implementation and legacy-pass factory live in the `.cpp`.
- Study note: header is intentionally minimal; all real logic is private to the `.cpp` implementation object.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.cpp`
- Purpose: function pass that removes `spv_ptrcast`-based IR patterns that Logical SPIR-V cannot represent directly, mainly around loads/stores through mismatched aggregate/vector pointer types.
- Important symbols: `SPIRVLegalizePointerCastImpl`, `buildAssignType` (emits `spv_assign_type` and updates `SPIRVGlobalRegistry`), `getPointerToFirstCompatibleType`, `buildLegalizedLoad`, `buildLegalizedStore`, vector helpers (`loadVectorFromVector`, `loadVectorFromArray`, `loadVectorFromMatrixArray`, `storeVectorFromVector`, `storeArrayFromVector`, `storeMatrixArrayFromVector`), and `legalizePointerCast`.
- Dependencies/integration: tightly coupled to `SPIRVGlobalRegistry`, `SPIRVSubtarget`, `SPIRVTargetMachine`, and SPIR-V intrinsics like `spv_gep`, `spv_bitcast`, `spv_insertelt`, `spv_extractelt`; runs as both new-PM and legacy `FunctionPass`.
- Behavior notes: collects all `spv_ptrcast` intrinsics first, rewrites each user class explicitly (`load`, `store`, `spv_store`, `spv_gep`, `spv_assign_ptr_type`), then erases deferred dead instructions; unhandled users are `llvm_unreachable`, reflecting the pass’s “must cover all ptrcast uses” design.
- Risks/study notes: many branches rely on strong type-shape assumptions and `assert`/`llvm_unreachable`; compatibility checks are permissive for vectors/arrays but not general aggregates; preserving alignment is handled for loads/stores but other metadata is not obviously copied; this file is core for understanding how LLVM IR aggregate memory layouts are normalized into SPIR-V-friendly access chains.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.h`
- Purpose: declares the pass wrapper for pointer-cast legalization.
- Important symbols: `SPIRVLegalizePointerCast`, storing `const SPIRVTargetMachine &TM` and exposing `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: forward-declares `SPIRVTargetMachine`; implementation requires target-specific registry/subtarget state from the TM.
- Study note: constructor injection of `TM` explains why legalization logic can query per-function subtarget data.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.cpp`
- Purpose: module pass that rewrites unsupported zero-sized arrays (`[0 x T]`) for SPIR-V environments where they are illegal.
- Important symbols: recursive predicates `hasZeroSizeArray` / `shouldLegalizeInstType`; `SPIRVLegalizeZeroSizeArraysImpl`; `legalizeType` (arrays become generic pointers; structs rebuilt recursively); `legalizeConstant`; visitor methods for `Alloca`, `Load`, `Store`, `Select`, `ExtractValue`, `InsertValue`; `TypeMap`, `GlobalMap`, `ToErase`.
- Dependencies/integration: depends on `SPIRVTargetMachine` and `storageClassToAddressSpace`; skips work for shader mode and AMD vendor triple; creates replacement globals before RAUW/erase to keep initializers and references legal.
- Behavior notes: zero-byte `alloca` becomes `alloca i8`; loads/selects/extracts of legalized array types are replaced with poison; stores are dropped; insertvalue collapses to the aggregate operand; globals with zero-sized arrays are recreated with legalized types and bitcasted back to old pointer types for use replacement.
- Risks/study notes: several TODOs explicitly leave GEP/PHI and struct-containing-zero-array instruction cases incomplete; array legalization is blunt (`[N x T]` to generic pointer for any array type that reaches `legalizeType`), so understanding caller reachability matters; appending globals get linkage rewritten to `ExternalWeakLinkage`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.h`
- Purpose: declares the new-PM pass wrapper for zero-size-array legalization.
- Important symbols: `SPIRVLegalizeZeroSizeArrays` with stored `const SPIRVTargetMachine &TM` and `run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: forward-declares `SPIRVTargetMachine`; implementation uses target-mode checks (`isShader`, AMD vendor handling).
- Study note: like the pointer-cast pass, target-machine injection is required because legality is environment-sensitive.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.cpp`
- Purpose: defines GlobalISel legalization rules and custom legalization helpers for the SPIR-V backend.
- Important symbols/configuration: constructor `SPIRVLegalizerInfo::SPIRVLegalizerInfo` builds a large legality table over scalar/vector/pointer LLTs; `MaxVectorSize` is shader-sensitive (`4` for shaders, `16` otherwise); helper predicates support extended integer modes gated by extensions; custom handlers include `legalizeLoad`, `legalizeStore`, `legalizeSpvBitcast`, `legalizeSpvInsertElt`, `legalizeSpvExtractElt`, `legalizeSpvConstComposite`, `legalizeIsFPClass`, and pointer-comparison fallback in `legalizeCustom`.
- Dependencies/integration: coupled to `SPIRVSubtarget`, `SPIRVGlobalRegistry`, GlobalISel `LegalizerHelper`, `MachineIRBuilder`, and SPIR-V-specific intrinsics/opcodes; converts between generic ops and SPIR-V intrinsics (`spv_bitcast`, `spv_extractelt`, `spv_insertelt`, `spv_gep`) to preserve SPIR-V typing semantics.
- Behavior notes: oversized/non-power-of-two vectors are often scalarized, split, or rebuilt with temporary stack storage; `G_BITCAST` is intentionally round-tripped through `spv_bitcast`; `G_IS_FPCLASS` is lowered manually while assigning SPIR-V types to every intermediate.
- Risks/study notes: this file centralizes many environment-dependent legality decisions, so regressions here can be wide; helper paths assume correct SPIR-V type assignments in `GR`; load/store vector splitting depends on memory operand alignment/offset propagation; the `G_IS_FPCLASS` lowering is intricate and worth separate study for type-assignment discipline.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.h`
- Purpose: declares the SPIR-V `LegalizerInfo` subclass.
- Important symbols: members `const SPIRVSubtarget *ST`, `SPIRVGlobalRegistry *GR`; overrides `legalizeCustom` and `legalizeIntrinsic`; private helpers `legalizeIsFPClass` and `legalizeBitcast`.
- Dependencies/integration: includes `SPIRVGlobalRegistry.h` and GlobalISel `LegalizerInfo.h`; serves as the bridge between generic legalization infrastructure and SPIR-V-specific typing/extension logic.
- Study note: the header shows the custom legalizer surface area is intentionally narrow; most opcode handling is data-driven in the constructor.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.cpp`
- Purpose: lowers SPIR-V `MachineInstr` operands into `MCInst` operands for final emission.
- Important symbols: `SPIRVMCInstLower::lower`; handles operand kinds `MO_GlobalAddress`, `MO_MachineBasicBlock`, `MO_Register`, `MO_Immediate`, and `MO_FPImmediate`; propagates printer width flags from MI to MCInst.
- Dependencies/integration: relies on `SPIRV::ModuleAnalysisInfo` for global-object registers, MBB registers, register aliases, and ext-inst-set registers; fatal-errors on unknown globals because numbering/collection must have happened earlier.
- Risks/study notes: `MO_FPImmediate` uses `createDFPImm(MO.getFPImm()->getValueAPF().convertToFloat())`, which is a lossy-looking path for non-float widths; `OpExtInst` operand index `2` is hard-coded as the ext-inst-set slot.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.h`
- Purpose: declares the MI-to-MC lowering helper.
- Important symbols: `class SPIRVMCInstLower` with single `lower(...)` entrypoint.
- Dependencies/integration: forward-declares `MCInst`, `MachineInstr`, and `SPIRV::ModuleAnalysisInfo`; implementation lives entirely in the `.cpp`.
- Study note: tiny API surface reflects that most state is carried through `ModuleAnalysisInfo`, not the lowerer object.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMergeRegionExitTargets.cpp`
- Purpose: function pass that rewrites convergence regions with multiple external exit targets so each region exits through one synthetic block.
- Important symbols: `createExitVariable`, `createVariable`, `runOnConvergenceRegionNoRecurse`, recursive DFS wrapper `runOnConvergenceRegion`, debug validator `validateRegionExits`, and pass wrapper `SPIRVMergeRegionExitTargetsLegacy`.
- Dependencies/integration: depends on `SPIRVConvergenceRegionAnalysis`, `LoopInfo`, dominator/loop infrastructure, and LLVM IR CFG rewriting utilities; new exit block stores an integer tag in an `alloca`, then dispatches through a `switch`.
- Behavior notes: exit targets and exit blocks are stabilized by function order for deterministic codegen; each exit block stores a constant/selected tag before branching; external successors are rewired to the new block; the new block is inserted into ancestor region block sets.
- Risks/study notes: comment says the algorithm is intentionally inefficient and recomputes via repeated top-down retries; only `return`, unconditional branch, and conditional branch terminators are handled, with `switch` explicitly TODO; inserted `alloca`/store/load can perturb optimization and SSA quality.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMergeRegionExitTargets.h`
- Purpose: declares the new-PM pass wrapper for region-exit merging.
- Important symbols: `SPIRVMergeRegionExitTargets` with `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: implementation requires convergence-region analysis and loop analysis; header keeps no target-specific state.
- Study note: the pass is CFG-structural rather than SPIR-V-intrinsic-specific, despite living under the SPIR-V target.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.cpp`
- Purpose: parses OpenCL kernel argument metadata relevant to SPIR-V lowering.
- Important symbols: internal helper `getOCLKernelArgAttribute`, exported `getOCLKernelArgAccessQual` and `getOCLKernelArgTypeQual`.
- Dependencies/integration: reads either function-attached metadata or falls back to module named metadata `opencl.kernels`; assumes `CallingConv::SPIR_KERNEL`.
- Behavior notes: fallback path scans a flattened `!opencl.kernels` entry, detects the target kernel function by name, then matches attribute nodes by leading string operand.
- Risks/study notes: only operand access/type qualifiers are exposed here; function-name matching in named metadata is simple and assumes a particular metadata shape.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.h`
- Purpose: declares metadata query helpers for SPIR-V-targeted IR.
- Important symbols: `getOCLKernelArgAccessQual`, `getOCLKernelArgTypeQual`.
- Dependencies/integration: includes LLVM metadata/module headers; consumers can call these without depending on SPIR-V backend internals.
- Study note: header scope is narrow; it exposes only the OpenCL kernel attribute queries implemented in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVModuleAnalysis.cpp`
- Purpose: central module-level analysis pass that computes SPIR-V module requirements/capabilities/extensions, global ID numbering, declaration hoisting/deduplication, and module-section instruction collection for emission.
- Important symbols/configuration: `SPIRVModuleAnalysis::MAI` (`ModuleAnalysisInfo`); CLI options `spv-dump-deps` and `avoid-spirv-capabilities`; requirement machinery (`getSymbolicOperandRequirements`, `RequirementHandler::*`); pipeline steps `setBaseInfo`, `patchPhis`, `addMBBNames`, `collectFPFastMathDefaults`, `addDecorations`, `collectReqs`, `collectDeclarations`, `numberRegistersGlobally`, `processOtherInstrs`.
- Dependencies/integration: deeply tied to `SPIRVSubtarget`, `SPIRVTargetMachine`, `SPIRVGlobalRegistry`, `SPIRVInstrInfo`, `MachineModuleInfo`, MIR opcode conventions, SPIR-V symbolic operand tables, LLVM metadata, and final asm-printer needs. `SPIRVMCInstLower` later consumes the IDs/sections built here.
- Behavior notes: base info derives addressing/memory model and source language/version from named metadata with OpenCL defaults; declaration collection recursively walks def-use dependencies and deduplicates type/constants by instruction signature; other module-scope instructions are grouped into logical sections (`MB_*`) and duplicate decorations are filtered/merged specially for `FPFastMathMode`; requirements are inferred from a very large opcode switch plus execution-mode metadata and function attributes.
- Risks/study notes: this file is a major semantic choke point. It uses many fatal-error/assert paths, hard-coded operand indices, and visible TODO/dead-code comments; `collectReqs` is called twice in `runOnModule`, which may be intentional for ordering robustness but is worth verifying; signature-based dedup plus register-aliasing assumptions are subtle; fast-math handling spans both MI flags and execution-mode metadata, so consistency bugs can surface here before emission.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVModuleAnalysis.h`
- Purpose: declares module-analysis data structures and the legacy `ModulePass` that prepares SPIR-V module emission state.
- Important symbols: `SPIRV::ModuleSectionType`, `SPIRV::Requirements`, `SPIRV::RequirementHandler`, `SPIRV::ModuleAnalysisInfo`, and `SPIRVModuleAnalysis` methods for declaration collection, numbering, and section assembly.
- Dependencies/integration: includes SPIR-V base info, global registry, and utility headers; `ModuleAnalysisInfo` is shared state for later lowering/emission passes and holds aliases, module sections, ext-inst-set IDs, global-object IDs, requirement sets, and fast-math-default mappings.
- Risks/study notes: `ModuleAnalysisInfo` is mutable shared state with several implicit invariants (aliases must exist before emission, `MaxID` monotonic, section lists deduped correctly); the header makes clear this pass is legacy-PM only in declaration form, even though consumers may use its results broadly.
