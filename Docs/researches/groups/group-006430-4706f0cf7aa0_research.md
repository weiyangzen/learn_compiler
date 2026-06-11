## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.cpp`
- Purpose: main AMDGPU `AsmPrinter` implementation for both textual assembly and object emission. It owns late target-streamer initialization, per-function resource emission, HSA/PAL metadata emission, and AMDGPU-specific ELF side sections.
- Important symbols/config:
  - Pass registration: `LLVMInitializeAMDGPUAsmPrinter`, `createAMDGPUAsmPrinterPass`.
  - Lifecycle: `doInitialization`, `emitStartOfAsmFile`, `runOnMachineFunction`, `emitFunctionBodyStart`, `endFunction`, `emitEndOfAsmFile`, `doFinalization`.
  - Resource/program state: `CurrentProgramInfo`, `RI` (`MCResourceInfo`), `getSIProgramInfo`, `validateMCResourceInfo`, `createOccupancy`.
  - ABI/object metadata: `getAmdhsaKernelDescriptor`, `getAmdKernelCode`, `EmitProgramInfoSI`, `EmitPALMetadata`, `emitAMDGPUInfo`, `collectCallEdge`, `emitDVgprSymbol`.
- Dependencies: `GCNSubtarget`, `SIMachineFunctionInfo`, `AMDGPUResourceUsageAnalysis`, `AMDGPUTargetStreamer`, `HSAMD::MetadataStreamer`, `AMDGPUMCExpr`, `MCKernelDescriptor`, ELF/MC streamer APIs. Most decisions branch on target OS (`AMDHSA`, `AMDPAL`, non-HSA/Mesa-like paths) and code object version.
- Integration role: this is the final backend stage translating machine-function/resource facts into emitted symbols, notes, descriptors, comments, and AMDGPU-specific sections like `.amdgpu.info`, `.AMDGPU.gpr_maximums`, `.AMDGPU.csdata`, `.AMDGPU.disasm`.
- Risks:
  - Heavy use of deferred `MCExpr` evaluation means correctness depends on finalization ordering.
  - Module/function target ID consistency checks (`xnack`, `sramecc`) can reject mixed settings late.
  - Object-linking mode deliberately defers some cross-function resource validation to the linker; non-object-linking validates locally.
  - Many OS/generation/version-specific branches make behavioral drift easy when adding new subtargets.
- Study notes: start from `runOnMachineFunction`, then trace how `RI.gatherResourceInfo` feeds `getSIProgramInfo`, how entry functions differ from callable functions, and how finalization emits aggregated info/call-graph metadata.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.h`
- Purpose: class declaration for the AMDGPU assembly printer and its AMDGPU-specific state.
- Important symbols/config:
  - Stateful fields: `CodeObjectVersion`, `ResourceUsage`, `RI`, `CurrentProgramInfo`, `HSAMetadataStream`, `DirectCallEdges`, `FunctionInfos`, disassembly buffers, `IsTargetStreamerInitialized`.
  - Core APIs: `runOnMachineFunction`, `doInitialization`, `doFinalization`, `emitFunctionBodyStart`, `emitGlobalVariable`, `emitAMDGPUInfo`, `validateMCResourceInfo`, `EmitProgramInfoSI`, `EmitPALMetadata`, `lowerConstant`, `emitInstruction`.
- Dependencies: `AsmPrinter` base class, `AMDGPUTargetStreamer`, `AMDGPUResourceUsageAnalysis`, `SIProgramInfo`, `MCResourceInfo`.
- Integration role: exposes the AMDGPU-specific hooks used by generic `AsmPrinter` flow and separates interface from the very large implementation file.
- Risks: several helpers are only meaningful with tightly-coupled implementation invariants, especially `CurrentProgramInfo`, `RI`, and late validation; consumers changing lifecycle order can easily break them.
- Study notes: use this header as a map of the implementation: initialization, per-function lowering, metadata/resource emission, then finalization.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAtomicOptimizer.cpp`
- Purpose: function pass and new-PM pass that coalesces wavefront atomics into a single atomic per wave when the target address is uniform, reducing contention.
- Important symbols/config:
  - Entry points: `AMDGPUAtomicOptimizer::runOnFunction`, `AMDGPUAtomicOptimizerPass::run`.
  - Candidate collection: `visitAtomicRMWInst`, `visitIntrinsicInst`, `ReplacementInfo`.
  - Scan/reduction builders: `buildReduction`, `buildScan`, `buildShiftRight`, `buildScanIteratively`, `buildNonAtomicBinOp`, `getIdentityValueForAtomicOp`.
  - Rewrite engine: `optimizeAtomic`.
  - Strategy control: `ScanOptions` with DPP vs iterative behavior; pass disables itself for `ScanOptions::None` or single-lane execution.
- Dependencies: `UniformityInfo`, `DomTreeUpdater`, `GCNSubtarget`, AMDGPU intrinsics (`ballot`, `mbcnt`, `update_dpp`, `readlane`, `writelane`, `readfirstlane`, `ps_live`), CFG utilities like `SplitBlockAndInsertIfThen`.
- Integration role: mid-end/IR AMDGPU optimization before instruction selection; rewrites atomics and intrinsics into wave-level cross-lane communication plus one actual atomic.
- Risks:
  - Only certain atomic ops, address spaces, and types are handled.
  - Divergent values require either DPP support or the slower iterative CFG-expanding path.
  - Pixel shaders need helper-lane masking; correctness depends on the inserted control-flow/PHI structure.
  - Floating-point handling has explicit caveats around NaN/sign-preservation and first-lane correction.
- Study notes: compare the DPP path against the iterative path; the pass is mostly about proving uniform address + synthesizing scan/reduction + reconstructing per-lane return values.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributes.def`
- Purpose: X-macro list of AMDGPU function attributes that mean “this implicit kernel input is not needed”.
- Important symbols/config: entries like `amdgpu-no-dispatch-ptr`, `amdgpu-no-queue-ptr`, `amdgpu-no-workitem-id-y`, `amdgpu-no-flat-scratch-init`, `amdgpu-no-wwm`.
- Dependencies: intended for repeated inclusion; consumers define `AMDGPU_ATTRIBUTE` to generate enums, masks, and string tables.
- Integration role: canonical source for implicit-input attribute naming, especially in `AMDGPUAttributor.cpp`.
- Risks: ordering is semantic because consumers build bit positions from inclusion order; adding/removing entries changes masks and enums everywhere this file is expanded.
- Study notes: read alongside the attributor enums/macros to see how one list drives positions, bitmasks, and manifest strings.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributor.cpp`
- Purpose: AMDGPU-specific Attributor integration that infers/propagates AMDGPU function attributes and resource-related properties across the call graph.
- Important symbols/config:
  - Global knob: `IndirectCallSpecializationThreshold`.
  - Implicit-input machinery: `intrinsicToAttrMask`, enums/masks built from `AMDGPUAttributes.def`, `AMDGPUInformationCache`, `AAAMDAttributesFunction`.
  - Other attributes: `AAUniformWorkGroupSize`, `AAAMDFlatWorkGroupSize`, `AAAMDMaxNumWorkgroups`, `AAAMDWavesPerEU`, `AAAMDGPUMinAGPRAlloc`, `AAAMDGPUClusterDims`.
  - Driver: `runImpl`, `AMDGPUAttributorPass::run`, `AMDGPUAttributorCGSCCPass::run`.
- Dependencies: LLVM Attributor framework, `GCNSubtarget`, `AMDGPUTargetMachine`, AMDGPU/R600 intrinsics, pointer-info analyses, call-edge analysis, target attributes/helpers.
- Integration role: target-specific deduction/manifester layer. It turns use-patterns, call-graph propagation, constant inspection, and subtarget capabilities into concrete function attributes that later backend stages consume.
- Risks:
  - Unknown callees/non-`nocallback` intrinsics often force pessimistic fixpoints.
  - Code object version and aperture-register availability materially change implicit-input requirements.
  - Sanitizer attributes override otherwise-inferable “no implicit input” conclusions.
  - Constant-expression scanning for addrspace casts/DS globals is subtle and easy to regress.
- Study notes: the key pattern is `initialize` -> `updateImpl` -> `manifest` per abstract attribute. `AMDGPUInformationCache` is the central AMDGPU-specific fact source.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.cpp`
- Purpose: `ScheduleDAGMutation` that adds synthetic latency to specific barrier dependencies so the scheduler prefers to place independent work around fences and barrier waits.
- Important symbols/config:
  - CLI knob: `amdgpu-barrier-signal-wait-latency` (default 16).
  - Core helpers: `BarrierLatency`, `addLatencyToEdge`, `BarrierLatency::apply`.
  - Hardcoded fence latency: `FenceLatency = 2000`.
- Dependencies: `ScheduleDAGInstrs`, `SIInstrInfo` barrier classification, `GCNSubtarget`, sync-scope IDs from `LLVMContext`.
- Integration role: scheduler heuristic, not semantic lowering. It mutates dependency latencies for:
  - `ATOMIC_FENCE` barrier edges from relevant preceding loads.
  - `S_BARRIER_SIGNAL` -> `S_BARRIER_WAIT` edges.
- Risks:
  - Heuristic constants are architecture-sensitive and may over/under-bias scheduling.
  - Scope filtering ignores several sync scopes, including optionally `workgroup` on older targets.
  - Fence handling only considers predecessor loads, not broader memory patterns.
- Study notes: read as a post-DAG dependency tuning pass; the main logic is edge selection, not instruction semantics.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.h`
- Purpose: minimal declaration for the barrier-latency DAG mutation factory.
- Important symbols/config: `createAMDGPUBarrierLatencyDAGMutation(MachineFunction *MF)`.
- Dependencies: `ScheduleDAGMutation` and `MachineFunction`.
- Integration role: header used by scheduler configuration code to request the AMDGPU-specific mutation without exposing implementation details.
- Risks: none beyond standard factory/API coupling.
- Study notes: all real behavior is in the `.cpp`; this file is purely the interface boundary.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for AMDGPU, covering kernels, shaders, fixed-ABI device functions, tail calls, whole-wave functions, and chain-call intrinsics.
- Important symbols/config:
  - Helper handlers: `AMDGPUOutgoingValueHandler`, `AMDGPUIncomingArgHandler`, `FormalArgHandler`, `CallReturnHandler`, `AMDGPUOutgoingArgHandler`.
  - Returns: `canLowerReturn`, `lowerReturnVal`, `lowerReturn`, `addOriginalExecToReturn`.
  - Formal args: `lowerFormalArgumentsKernel`, `lowerFormalArguments`, `lowerParameterPtr`, `lowerParameter`, `allocateHSAUserSGPRs`.
  - Call lowering: `passSpecialInputs`, `handleImplicitCallArguments`, `isEligibleForTailCallOptimization`, `lowerTailCall`, `lowerChainCall`, `lowerCall`, `getCallOpcode`, `addCallTargetOperands`.
- Dependencies: GlobalISel `CallLowering`, `SITargetLowering`, `SIMachineFunctionInfo`, `SIRegisterInfo`, `AMDGPUFunctionArgInfo`, `AMDGPULegalizerInfo`, AMDGPU intrinsics like `amdgcn_readfirstlane`.
- Integration role: this is the ABI bridge from generic IR call semantics to AMDGPU machine conventions, including explicit register assignment, stack object setup, implicit SGPR/VGPR input passing, and target-specific call opcodes.
- Risks:
  - Varargs are explicitly unsupported in normal call lowering.
  - Tail-call eligibility is strict: no indirect tail calls, register-preservation/calling-convention compatibility must hold, and stack argument fit is checked.
  - Kernel formal lowering currently rejects hidden-argument preload handling.
  - `readfirstlane` fixups for SGPR ABI correctness can introduce extra traffic when values temporarily reside in VGPRs.
  - Chain-call handling is specialized and flag-sensitive, especially dynamic VGPR mode.
- Study notes: follow the major split first: kernel formals vs non-kernel formals, then ordinary call vs tail call vs chain call. `CCState`/`CCAssignFn` drive most placement decisions.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.h`
- Purpose: public declaration of the AMDGPU GlobalISel call-lowering class.
- Important symbols/config:
  - Public API: `lowerReturn`, `lowerFormalArguments`, `lowerCall`, plus AMDGPU-specific helpers for tail calls and implicit-input passing.
  - Private helpers: parameter lowering, return lowering, `addOriginalExecToReturn`.
  - Static hooks declared for calling-convention assignment: `CCAssignFnForCall`, `CCAssignFnForReturn`.
- Dependencies: `CallLowering`, `GCNSubtarget`, `SIMachineFunctionInfo`, `MachineInstrBuilder`.
- Integration role: exposes the AMDGPU-specific call-lowering surface to GlobalISel and documents the major customization points present in the implementation.
- Risks: interface is broad and closely tied to AMDGPU ABI details; changes in calling convention or special-input rules ripple through many helpers.
- Study notes: use it as the high-level index before reading the `.cpp`; the method list closely mirrors the major lowering paths.
