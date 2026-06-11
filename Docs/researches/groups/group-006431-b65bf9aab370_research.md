## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallingConv.td`
Purpose: TableGen source for AMDGPU calling conventions and callee-saved register masks across shader, gfx, leaf-function, and chain-preserve cases.  
Key symbols/config: helper predicates `CCIfNotInReg`, `CCIfExtend`, `CCIfOrigTypeShaderCCIsSGPR`; calling conv defs such as `CC_SI_Gfx`, `CC_SI_SHADER`, `CC_AMDGPU_Func`, `RetCC_*`; CSR/regmask defs including `CSR_AMDGPU_*`, `AMDGPU_All*`.  
Dependencies/integration: relies on LLVM calling-convention TableGen primitives, AMDGPU register names (`SGPR*`, `VGPR*`, `AGPR*`), subtarget generation checks, and drives backend ABI lowering / register-mask emission.  
Risks/study notes: register reservations are encoded by explicit gaps/ranges, so off-by-one edits are ABI-sensitive; shader return logic treats some integer-like returns as SGPR-eligible based on original scalar type, while most values otherwise route through VGPRs.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.cpp`
Purpose: Implements a pre-RA machine scheduling strategy aimed at maximizing AMDGPU coexecution and balancing critical hardware-unit pressure.  
Key symbols/config: `GCNNoopPostScheduleDAG`, `classifyFlavor`, `HardwareUnitInfo::{insert,markScheduled,getNextTargetSU}`, `CandidateHeuristics` resource-pressure collection/sorting, `AMDGPUCoExecSchedStrategy::{pickNode,pickNodeFromQueue,tryCandidateCoexec,tryEffectiveStall}`, plus scheduler factory functions.  
Dependencies/integration: builds on `GCNSchedStrategy`, `ScheduleDAGMI`, `TargetSchedModel`, `SIInstrInfo`, `SIRegisterInfo`, and machine-scheduler ready queues; selected via `createGCNCoExecMachineScheduler`, with a no-op post-RA scheduler also provided.  
Risks/study notes: strategy is explicitly top-down only and assumes valid instruction scheduling models; `InstructionFlavor::MultiCycleVALU` is prioritized in initialization but `classifyFlavor` currently only returns `SingleCycleVALU`, so multi-cycle specialization appears dependent on future/other classification logic; many heuristics depend on DAG reachability and release-cycle estimates, so subtle changes can perturb schedule stability.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.h`
Purpose: Declares the coexecution scheduling abstractions, instruction-flavor taxonomy, debug reasons, hardware-unit accounting, and the scheduler strategy class.  
Key symbols/config: `InstructionFlavor`, `getFlavorName/getFlavorShortName`, `FlavorGroups`, `AMDGPUSchedReason`, `HardwareUnitInfo`, `CandidateHeuristics`, and `AMDGPUCoExecSchedStrategy`.  
Dependencies/integration: interfaces against `GCNSchedStrategy`, `MachineScheduler`, `SUnit`, `SchedBoundary`, `ScheduleDAGMI`, and AMDGPU `SI*` target classes.  
Risks/study notes: comments document intended invariants well, especially the agreement between dependency scheduling and critical-resource scheduling; header shows `HardwareUnitInfo` state is mutable scheduling metadata, not architectural truth, so call ordering matters.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCodeGenPrepare.cpp`
Purpose: Large IR-level AMDGPU preparation pass that rewrites math, division, PHIs, addrspace casts, loads, and selected intrinsics before instruction selection.  
Key symbols/config: hidden CLI toggles like `WidenLoads`, `BreakLargePHIs`, `UseMul24Intrin`, `ExpandDiv64InIR`, `DisableIDivExpand`, `DisableFDivExpand`; central visitor `AMDGPUCodeGenPrepareImpl`; targeted transforms include mul24 formation, integer division expansion/shrinking, fdiv/rsq/rcp/fdiv.fast/sqrt/log/fract rewrites, large-PHI breakup, nonnull addrspacecast lowering, mbcnt-to-workitem-id, and dot4 combines.  
Dependencies/integration: depends on `GCNSubtarget`, `AMDGPUTargetMachine`, `UniformityInfo`, TLI/TTI/AssumptionCache/DominatorTree/ValueTracking, AMDGPU intrinsics, and both legacy/new pass managers; many rewrites are explicitly shaped for SelectionDAG shortcomings or AMDGPU ISA properties.  
Risks/study notes: this file is ABI/codegen sensitive because it changes IR semantics via accuracy/denormal assumptions, fast-math interpretation, and CFG-affecting 64-bit division expansion; `DeadVals` deferred cleanup and `FlowChanged` preservation logic are central to correctness; comments often explain why a transform is backend-specific or intentionally deferred to later stages.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombine.td`
Purpose: TableGen definition of AMDGPU GlobalISel combine rules and combiner group composition across pre-legalizer, post-legalizer, and regbank stages.  
Key symbols/config: match-data defs (`fmin_fmax_legacy_matchdata`, `med3_matchdata`, etc.), individual `GICombineRule`s such as `rcp_sqrt_to_rsq`, `foldable_fneg`, `combine_fmul_with_select_to_fldexp`, mask/shift canonicalizations, and combiner groups `AMDGPUPreLegalizerCombiner`, `AMDGPUPostLegalizerCombiner`, `AMDGPURegBankCombiner`.  
Dependencies/integration: imports generic GlobalISel combine definitions and binds to C++ helper hooks like `matchFoldableFneg`, `applyMed3`, `Helper.applyBuildFn`, plus subtarget predicates such as `HasFminFmaxLegacy`, `Has16BitInsts`, `NotHasMed3_16`.  
Risks/study notes: rule ordering matters because these groups interleave generic and AMDGPU-specific combines; study alongside `AMDGPUCombinerHelper.cpp` to see actual legality/profitability logic behind TableGen pattern names.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.cpp`
Purpose: Implements AMDGPU-specific GlobalISel combine helpers, mainly around fneg folding, promoted f16 med3 expansion, `fmul+select -> fldexp`, and mask recognition.  
Key symbols/config: utility predicates `fnegFoldsIntoMI`, `opMustUseVOP3Encoding`, `hasSourceMods`, `allUsesHaveSourceMods`, `inverseMinMax`, and helper methods `match/applyFoldableFneg`, `match/applyExpandPromotedF16FMed3`, `matchCombineFmulWithSelectToFldexp`, `matchConstantIs32BitMask`.  
Dependencies/integration: uses `MachineIRBuilder`, `MachineRegisterInfo`, `MIPatternMatch`, `GCNSubtarget`, `SIInstrInfo`, AMDGPU opcodes/intrinsics, and is called from combine rules defined in `AMDGPUCombine.td`.  
Risks/study notes: many profitability checks are code-size/encoding aware, especially source-modifier and VOP3 decisions; multi-use fneg handling rewrites defs and recreates non-negated values, so register replacement order is delicate.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.h`
Purpose: Declares the AMDGPU-specific extension of `CombinerHelper`.  
Key symbols/config: constructor carrying `GCNSubtarget` and cached `SIInstrInfo`; public APIs mirror the helper implementations for foldable fneg, promoted f16 med3 expansion, `fmul+select -> fldexp`, and 32-bit mask matching.  
Dependencies/integration: thin interface layer between generated/handwritten combine rules and the implementation file.  
Risks/study notes: small header, but it defines the contract that TableGen-generated combiner code relies on, so signature changes ripple into generated combiner builds.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.cpp`
Purpose: Lowers `llvm.global_ctors`/`llvm.global_dtors` into special AMDGPU kernel entry points that walk linker-provided init/fini arrays.  
Key symbols/config: `createInitOrFiniKernelFunction`, `createInitOrFiniCalls`, `createInitOrFiniKernel`, `lowerCtorsAndDtors`, plus legacy/new PM pass wrappers. Generated kernels are named `amdgcn.device.init` and `amdgcn.device.fini`, use `AMDGPU_KERNEL`, flat work-group size `1,1`, and get `device-init`/`device-fini` attrs.  
Dependencies/integration: relies on linker symbols `__init_array_*` / `__fini_array_*`, AMDGPU global address space pointers, `appendToUsed`, and module-pass infrastructure.  
Risks/study notes: ctor callbacks are invoked forward, dtor callbacks reverse; file intentionally assumes no ctor arguments are passed; if a kernel with the reserved name already exists, creation is skipped.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.h`
Purpose: Declares the new-pass-manager wrapper for ctor/dtor lowering.  
Key symbols/config: `AMDGPUCtorDtorLoweringPass::run`.  
Dependencies/integration: only depends on `PassManager.h` and `Module`; implementation lives entirely in the `.cpp`.  
Risks/study notes: minimal surface area; the real behavior is in module transformation logic, not here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.cpp`
Purpose: DAG scheduling mutation that clusters shader export instructions and prefers position exports early.  
Key symbols/config: local `ExportClustering` mutation, helpers `isExport`, `isPositionExport`, `sortChain`, `buildCluster`, `removeExportDependencies`, and factory `createAMDGPUExportClusteringDAGMutation`.  
Dependencies/integration: uses `ScheduleDAGInstrs`, `SUnit` edges (`Barrier`, `Cluster`, `Artificial`), `SIInstrInfo::isEXP`, and AMDGPU export target operands.  
Risks/study notes: mutation removes existing export barrier deps, then reconstructs ordering/cluster edges; correctness depends on copying non-export dependencies to the chain head so computation is not interleaved into clustered exports.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.h`
Purpose: Declares the export-clustering DAG mutation factory.  
Key symbols/config: `createAMDGPUExportClusteringDAGMutation()`.  
Dependencies/integration: plugs into scheduler mutation registration via `ScheduleDAGMutation`.  
Risks/study notes: header is intentionally tiny; all semantics are implementation-side.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.cpp`
Purpose: Externalizes special globals used as OpenCL block-enqueue runtime handles so the runtime can locate them in the final object.  
Key symbols/config: `exportKernelRuntimeHandles`, legacy/new PM pass wrappers, special section name `.amdgpu.kernel.runtime.handle`; matching kernels with associated metadata also get external linkage and protected visibility.  
Dependencies/integration: walks module globals/functions, inspects section names and `MD_associated`, and updates linkage/DSO-local/visibility properties.  
Risks/study notes: transformation is narrow and section-name driven; comments note this is a workaround for lacking a better IR linkage/metadata model for “externally visible at object level but link-renamable” handles.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.h`
Purpose: Declares the new-pass-manager pass that externalizes AMDGPU kernel runtime handles.  
Key symbols/config: `AMDGPUExportKernelRuntimeHandlesPass::run`.  
Dependencies/integration: simple module pass interface.  
Risks/study notes: no policy here; all real matching logic is in the implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFeatures.td`
Purpose: TableGen definitions for core AMDGPU subtarget features.  
Key symbols/config: boolean features like `FeatureFP64`, `FeatureFMA`; parameterized feature classes for flat offset bits, addressable LDS size, wavefront size, and generation (`SubtargetFeatureGeneration`).  
Dependencies/integration: feeds subtarget feature parsing and generated `GCNSubtarget` configuration; values here influence instruction legality/encoding decisions elsewhere.  
Risks/study notes: many features encode numeric properties as strings into generated subtarget fields, so renaming or mismatching numeric suffixes would affect command-line feature spelling and generated predicates.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.cpp`
Purpose: Basic implementation of `AMDGPUFrameLowering`, currently only constructor/destructor plumbing plus stack-width query.  
Key symbols/config: `AMDGPUFrameLowering::getStackWidth` always returns `1`.  
Dependencies/integration: derives from `TargetFrameLowering`; comments describe intended vector-stack layout semantics for wider stack widths.  
Risks/study notes: hardcoded width means backend behavior ignores the richer conceptual model documented in comments; this is a likely extension point for targets/frontends needing non-scalarized stack layouts.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.h`
Purpose: Declares the AMDGPU frame-lowering class and stack-width API.  
Key symbols/config: constructor forwarding target frame parameters and `getStackWidth(const MachineFunction&)`.  
Dependencies/integration: shared base for AMDGPU frame-layout policy.  
Risks/study notes: the only AMDGPU-specific API exposed here is stack-width reporting, which matches the limited implementation in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGISel.td`
Purpose: Large TableGen source wiring AMDGPU GlobalISel operand matchers, node equivalences, custom renderers, and instruction-selection helper patterns.  
Key symbols/config: many `GIComplexOperandMatcher` defs (`gi_vsrc0`, `gi_vop3mods*`, `gi_smrd_*`, offsets/scratch/WMMA selectors), `GINodeEquiv` mappings from generic ops/intrinsics to AMDGPU pseudo/real nodes, helper pattern classes (`GISelSop2Pat`, `GISelVop2Pat`, etc.), and custom operand renderers like `gi_frameindex_to_targetframeindex`, `gi_extract_cpol`, `gi_fp_pow2_to_exponent`.  
Dependencies/integration: includes `AMDGPU.td` and `AMDGPUCombine.td`; this is core GlobalISel selection glue between generic MIR and AMDGPU-specific instructions/patterns.  
Risks/study notes: it encodes many selection-time ABI/legalization distinctions that SelectionDAG handled differently; comments around glue-less loads/stores and intrinsic equivalences are useful guides for why seemingly duplicate nodes exist.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGenRegisterBankInfo.def`
Purpose: Static register-bank mapping tables used by `AMDGPURegisterBankInfo` for GlobalISel bank selection and value decomposition.  
Key symbols/config: `PartialMappingIdx`, `PartMappings`, `ValMappings`, special split tables `SGPROnly64BreakDown` / `ValMappingsSGPR64OnlyVGPR32`, and lookup helpers `getValueMapping`, `getValueMappingSGPR64Only`, `getValueMappingSplit64`.  
Dependencies/integration: references `SGPRRegBank`, `VGPRRegBank`, `AGPRRegBank`, `VCCRegBank`; consumed by register-bank info code to assign widths like 96/288/320/352/384 bits and split 64-bit values when necessary.  
Risks/study notes: this is manual/static data despite the filename note that it “should be generated by TableGen”; index alignment between enums and array slots is critical, and assertions only catch some mismatches.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelDivergenceLowering.cpp`
Purpose: MachineFunction pass that lowers divergent and temporally divergent GlobalISel values, especially `i1` phis, into lane-mask form.  
Key symbols/config: pass `AMDGPUGlobalISelDivergenceLowering`, helper subclass `DivergenceLoweringHelper`, methods for candidate collection, lane-mask constraining, merge construction, `lowerTemporalDivergence`, `lowerTemporalDivergenceI1`, and final `lowerPhis()` call inherited from `PhiLoweringHelper`.  
Dependencies/integration: relies on `MachineUniformityAnalysis`, dominator/postdominator trees, `SILowerI1Copies` lane-mask lowering support, `AMDGPUGlobalISelUtils`, and AMDGPU-specific lane-mask opcodes from `LaneMaskConstants`.  
Risks/study notes: ordering is deliberate: temporal divergence lowering runs before generic phi lowering because phi lowering can delete or over-merge needed structures; comments note current dependence on LCSSA-like single-incoming phis for some uniform uses outside cycles.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.cpp`
Purpose: Miscellaneous GlobalISel utilities for AMDGPU: base+offset extraction, intrinsic lane-mask identification, and scalable “read lane” builders.  
Key symbols/config: `getBaseWithConstantOffset`, `IntrinsicLaneMaskAnalyzer::{initLaneMaskIntrinsics,isS32S64LaneMask}`, templated `buildReadLane` helpers, and public `buildReadAnyLane` / `buildReadFirstLane`.  
Dependencies/integration: uses MIR pattern matching, value tracking, register-bank info, AMDGPU-specific generic opcodes/intrinsics, and is shared by divergence lowering / GISel transforms needing SGPR reads from VGPR sources.  
Risks/study notes: `getBaseWithConstantOffset` is intentionally conservative around `nuw` and pointer-int casts; read-lane helpers split non-32-bit values into legal chunks before merging back, so type decomposition rules matter for correctness.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.h`
Purpose: Declares small reusable AMDGPU GlobalISel utilities.  
Key symbols/config: `getBaseWithConstantOffset`, `IntrinsicLaneMaskAnalyzer`, `buildReadAnyLane`, and `buildReadFirstLane`.  
Dependencies/integration: interface used by multiple AMDGPU GlobalISel passes/helpers; forward declares MIR and register-bank types to keep compile coupling low.  
Risks/study notes: header comments capture an important limitation: lane-mask analysis intentionally finds only selected `s32/s64` mask forms because TableGen/uniformity rules already force many others into SGPR-friendly paths.
