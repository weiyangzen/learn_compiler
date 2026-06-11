## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelArguments.cpp`
- Purpose: function pass that rewrites `AMDGPU_KERNEL` IR arguments into explicit loads from `amdgcn_kernarg_segment_ptr`, using subtarget-provided kernarg base/size/offset info; it also skips `inreg` args, rewrites `byref` args to pointer GEPs, widens sub-dword scalars for shift/extract lowering, and preserves v3 vector load shape via a v4 load plus shuffle.
- Key symbols/deps/integration: `lowerKernelArguments`, `addAliasScopeMetadata`, `getInsertPt`; depends on `GCNSubtarget`, `TargetPassConfig`, `DominatorTree`, `DataLayout`, capture/alias analyses, and emits metadata such as `!invariant.load`, `!range`, `!nonnull`, `!dereferenceable`, `!alias.scope`, `!noalias`. Risks/study notes: alignment is called out as partially broken with explicit arg offsets, local/region pointer args are skipped on targets without usable DS offsets, and the pass mutates argument uses aggressively, so downstream assumptions about original IR arguments no longer hold.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelAttributes.cpp`
- Purpose: module/function pass that folds kernel launch metadata and implicit argument loads into constants/range metadata, mainly using `reqd_work_group_size`, `uniform-work-group-size`, and `amdgpu-max-num-workgroups` to simplify dispatch/implicit-arg reads and `get_local_size`-style code.
- Key symbols/deps/integration: `processUse`, `annotateGridSizeLoadWithRangeMD`, `annotateGroupSizeLoadWithRangeMD`, `annotateGridDimsLoadWithRangeMD`, `computeNumGridDims`; depends on `amdgcn_implicitarg_ptr` vs `amdgcn_dispatch_ptr` selection by code object version, `PatternMatch`, `ConstantFoldIntegerCast`, and AMDGPU dispatch packet/implicit-arg field offsets. Risks/study notes: pattern matching is intentionally narrow (`simple` loads, specific offsets, no merged loads), existing stricter range metadata is not merged, and semantic behavior changes depend on attributes being correct.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerModuleLDSPass.cpp`
- Purpose: major LDS lowering pass that removes non-kernel-function dependence on raw LDS globals by re-partitioning LDS accesses into module/table/kernel/hybrid strategies, creating replacement structs/tables, assigning per-kernel IDs, and recording absolute LDS addresses for backend layout enforcement.
- Key symbols/deps/integration: central class `AMDGPULowerModuleLDS`; major helpers include `partitionVariablesIntoIndirectStrategies`, `lowerModuleScopeStructVariables`, `lowerKernelScopeStructVariables`, `buildLookupTable`, `lowerDynamicLDSVariables`, `runOnModuleNormal`, `runOnModuleLinkTime`, `createLDSVariableReplacement`, and `refineUsesAlignmentAndAA`. It depends heavily on `AMDGPUMemoryUtils`, `CallGraph`, `OptimizedStructLayout`, alias metadata, `amdgcn_lds_kernel_id`, backend consumption of `MD_absolute_symbol`, and function metadata like `"llvm.amdgcn.lds.kernel.id"` / `"amdgpu-lds-size"`.
- Risks/study notes: this file is full of explicit limitations and backend contracts: name-based kernel-to-struct mapping is fragile, repeated-pass/debug renaming can break invariants, link-time mode changes semantics substantially, hybrid heuristics are deterministic but nontrivial, and correctness relies on later passes preserving metadata and not introducing conflicting LDS objects.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerVGPREncoding.cpp`
- Purpose: late machine pass for gfx1250-class targets with 1024 addressable VGPRs; it scans machine instructions, computes required high VGPR MSBs per operand role, and inserts/updates `S_SET_VGPR_MSB` so physical encodings above `v255` are interpreted correctly.
- Key symbols/deps/integration: `AMDGPULowerVGPREncoding::run`, `setMode`, `computeMode`, `handleClause`, `handleCoissue`, `handleSetregMode`, `updateSetregModeImm`; depends on `GCNSubtarget`, `SIInstrInfo`, register classes/indexing, AMDGPU operand tables, clause semantics, and a hardware-specific hazard around `S_SETREG_IMM32_B32(MODE)` immediately followed by `S_SET_VGPR_MSB`.
- Risks/study notes: pass correctness is extremely pipeline-order sensitive, assumes default-zero MSBs at non-fallthrough block entries for readability/ABI reasons, mutates/discards clause structure and wait instructions, and has subtle stateful behavior (`MostRecentModeSet`, `XCntIsZero`) that warrants targeted MIR regression study.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerVGPREncoding.h`
- Purpose: declares the new-pass-manager wrapper `AMDGPULowerVGPREncodingPass`.
- Key symbols/deps/integration: `run(MachineFunction&, MachineFunctionAnalysisManager&)` and `OptionalPassInfoMixin`; depends only on machine pass manager types and is the public entry point used by pipeline setup.
- Risks/study notes: minimal surface area here; actual semantics live entirely in the `.cpp`, so this header mainly matters for pass registration/inclusion boundaries.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.cpp`
- Purpose: lowers AMDGPU `MachineInstr` to `MCInst`, including pseudo expansion choices, symbol/relocation lowering, LDS absolute-address folding, and verbose asm/disassembly comments.
- Key symbols/deps/integration: `AMDGPUMCInstLower::lowerOperand`, `lower`, `lowerT16D16Helper`, `lowerT16FmaMixFP16`; `AMDGPUAsmPrinter::emitInstruction` uses it after validation and handles comments for pseudo/meta ops, block VGPR transfers, and VGPR-MSB state. It depends on `SIInstrInfo`, `AMDGPUInstPrinter`, `AMDGPUMachineFunctionInfo::getLDSAbsoluteAddress`, MC expr specifiers, and generated pseudo-lowering tables.
- Risks/study notes: pseudo lowering is partly ad hoc (`SI_CALL`, `S_SETPC_B64_return`, t16 helpers), emission behavior differs in verbose mode, and LDS absolute-address substitution is a critical backend contract with the LDS lowering pass.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.h`
- Purpose: declares `AMDGPUMCInstLower` and a local helper for lowering certain constant `addrspacecast` null pointers.
- Key symbols/deps/integration: methods `lowerOperand`, `lower`, `lowerT16D16Helper`, `lowerT16FmaMixFP16`; inline `lowerAddrSpaceCast` converts private/local null-pointer casts into target null constants for MC emission.
- Risks/study notes: header embeds an anonymous-namespace inline helper, so behavior is translation-unit local; the null-cast lowering is intentionally narrow and only covers constant addrspacecast nulls.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.cpp`
- Purpose: builds per-function MC symbol expressions for resource usage propagation across the call graph, plus module-wide maxima symbols for VGPR/AGPR/SGPR/named-barrier accounting.
- Key symbols/deps/integration: `gatherResourceInfo`, `assignResourceInfoExpr`, `flattenedCycleMax`, `finalize`, `createTotalNumVGPRs`, `createTotalNumSGPRs`; depends on `AMDGPUResourceUsageAnalysis`, `AMDGPUMCExpr` variants (`max`, `or`, extra SGPRs, total VGPRs), target symbol naming, and object-linking mode in `AMDGPUTargetMachine`.
- Risks/study notes: recursion handling is intentionally heuristic and only robust for expected expression shapes, indirect calls force worst-case module maxima for some resources, and object-linking mode disables transitive propagation entirely in favor of concrete local symbols.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.h`
- Purpose: declares the MC resource propagation API and resource-kind taxonomy.
- Key symbols/deps/integration: enum `ResourceInfoKind`, max-candidate accumulators, symbol getters, `gatherResourceInfo`, `finalize`, and helpers for total SGPR/VGPR expressions; depends on `AMDGPUResourceUsageAnalysis` and `AMDGPUMCExpr`.
- Risks/study notes: comments capture an important contract difference between normal compilation and link-time object linking; implementation complexity is concentrated in recursion/resource propagation semantics, not in this header.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.cpp`
- Purpose: AMDGPU-specific MIR formatter/parser for immediate mnemonics (`s_waitcnt`, `s_waitcnt_depctr`, `s_delay_alu`) and custom pseudo source values.
- Key symbols/deps/integration: `printImm`, `parseImmMnemonic`, `printSWaitcntImm`, `printSWaitAluImm`, `printSDelayAluImm`, and matching parse helpers; depends on `AMDGPUBaseInfo` bitfield encode/decode helpers, ISA-version-specific masks, and `SIMachineFunctionInfo` for `GWSResource`.
- Risks/study notes: parsing allows legacy raw integers for compatibility, some bounds are strict (`Num >= Max` rejected), and the string grammar is target-specific enough that MIR tests are the main stability surface.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.h`
- Purpose: declares the AMDGPU MIR formatter override points.
- Key symbols/deps/integration: overrides for `printImm`, `parseImmMnemonic`, and `parseCustomPseudoSourceValue`, plus private helpers for waitcnt/wait_alu/delay_alu formatting; depends on `MIRFormatter` and `AMDGPUBaseInfo`.
- Risks/study notes: thin interface layer; any format drift between printer and parser will show up as MIR round-trip breakage rather than compile-time issues.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.cpp`
- Purpose: per-function storage for explicit kernarg sizing, LDS/GDS allocation state, dynamic LDS usage, entry-function traits, named-barrier counting, and several AMDGPU function attributes.
- Key symbols/deps/integration: constructor parses attributes like `"amdgpu-memory-bound"`, `"amdgpu-wave-limiter"`, `"amdgpu-gds-size"`, `"amdgpu-lds-size"`; key methods are `allocateLDSGlobal`, `getLDSKernelIdMetadata`, `getLDSAbsoluteAddress`, and `setDynLDSAlign`. It depends on `AMDGPUMemoryUtils`, `AMDGPUBaseInfo`, subtarget kernarg sizing, and metadata emitted by LDS lowering.
- Risks/study notes: absolute LDS address handling is guarded by fatal checks, dynamic LDS alignment assumes no later LDS allocation conflicts, and correctness depends on metadata/name conventions established earlier in the IR pipeline.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.h`
- Purpose: declares AMDGPU machine-function state used across instruction selection and later backend stages.
- Key symbols/deps/integration: fields for `ExplicitKernArgSize`, LDS/GDS sizes, `DynLDSAlign`, named barriers, entry/module-entry/chain flags, and performance hints; public API exposes LDS allocation, dynamic LDS toggles, and metadata decoders.
- Risks/study notes: many invariants are implicit from the `.cpp` implementation, especially around LDS absolute addresses and dynamic LDS alignment; consumers need to respect address-space distinctions.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineModuleInfo.cpp`
- Purpose: initializes AMDGPU-specific synchronization-scope IDs in `MachineModuleInfo`.
- Key symbols/deps/integration: constructor interns scope IDs such as `"agent"`, `"workgroup"`, `"wavefront"`, `"cluster"`, and their `*-one-as` variants into the LLVM context.
- Risks/study notes: no policy logic here beyond scope creation; the real semantics are in the header helpers and downstream memory-model consumers.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineModuleInfo.h`
- Purpose: stores AMDGPU synchronization-scope IDs and exposes inclusion logic for the AMDGPU memory model.
- Key symbols/deps/integration: getters for cross-address-space and single-address-space scopes, `getSyncScopeInclusionOrdering`, `isOneAddressSpace`, and `isSyncScopeInclusion`; depends on LLVM sync-scope IDs and AMDGPU’s inclusive-scope semantics.
- Risks/study notes: inclusion rules are target-specific and asymmetric for one-address-space scopes; unsupported scopes return `std::nullopt`, so callers must handle tri-state results.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.cpp`
- Purpose: defines a scheduler mutation that keeps specific producer/consumer pairs adjacent, mainly condition-register producers feeding VOPs that can shrink when `VCC` is readily available.
- Key symbols/deps/integration: `shouldScheduleAdjacent` checks `V_ADDC_U32_e64`, `V_SUBB_U32_e64`, `V_SUBBREV_U32_e64`, `V_CNDMASK_B32_e64` and uses named operand `src2`; exposed via `createAMDGPUMacroFusionDAGMutation()`.
- Risks/study notes: intentionally small pattern set, strictly scheduler-facing, and profitability hinges on later encoding shrink opportunities rather than immediate semantic effects.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.h`
- Purpose: declares the AMDGPU macro-fusion DAG mutation factory.
- Key symbols/deps/integration: `createAMDGPUMacroFusionDAGMutation()` and the note that target-machine scheduler setup must install it explicitly.
- Risks/study notes: no behavior here unless pipeline wiring adds the mutation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMarkLastScratchLoad.cpp`
- Purpose: machine pass for GFX12+ that marks spill/reload scratch loads which are provably the last use of a scratch slot, enabling cache-eviction-oriented memory flags.
- Key symbols/deps/integration: `AMDGPUMarkLastScratchLoad::run` walks `LiveStacks` intervals and `SlotIndexes`, backtracks within a live segment to find the last stack-slot load, and sets `MOLastUse` on its first `MachineMemOperand`; depends on `LiveIntervals`, `LiveStacks`, `SlotIndexes`, and `SIInstrInfo::isLoadFromStackSlot`.
- Risks/study notes: logic is limited to stack-slot loads, ignores segments live through block end, assumes first memoperand is the relevant scratch MMO, and returns `PreservedAnalyses::all()` even though it mutates MMO flags.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.cpp`
- Purpose: shared AMDGPU memory/LDS utilities for alignment, LDS classification, LDS-use discovery across call graphs, attribute stripping on reachable functions, and MemorySSA-based clobber reasoning.
- Key symbols/deps/integration: `getAlign`, `isNamedBarrier`, `isDynamicLDS`, `isLDSVariableToLower`, `eliminateConstantExprUsesOfLDSFromAllInstructions`, `getUsesOfLDSByFunction`, `getTransitiveUsesOfLDS`, `removeFnAttrFromReachable`, `isReallyAClobber`, `isClobberedInFunction`; depends on `CallGraph`, `MemorySSA`, AA, constant-user conversion, and AMDGPU barrier intrinsics.
- Risks/study notes: LDS-use analysis assumes worst case for unknown/escaped calls, rejects mixed absolute/non-absolute LDS globals, and named barriers are treated specially and filtered from some maps; these utilities underpin `AMDGPULowerModuleLDSPass`, so mistakes here propagate widely.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.h`
- Purpose: declares AMDGPU memory/LDS utility APIs and shared map types.
- Key symbols/deps/integration: `FunctionVariableMap`, `VariableFunctionMap`, `LDSUsesInfoTy`, and declarations for LDS classification, call-graph use collection, reachable-attribute stripping, and MemorySSA clobber checks.
- Risks/study notes: the header exposes the conceptual boundary between LDS discovery/lowering support and the main lowering passes; understanding these typedefs and `LDSUsesInfoTy` is useful before reading the large LDS pass.
