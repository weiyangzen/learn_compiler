## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.cpp`
- Purpose: builds AMDHSA kernel metadata documents for AMDGPU code objects, then emits them through `AMDGPUTargetStreamer` as MsgPack-backed YAML-like metadata.
- Important symbols: `getArgumentTypeAlign` normalizes byref vs normal argument typing/alignment; `getEnqueuedBlockSymbolName` resolves the runtime handle symbol for device enqueue; `DumpHSAMetadata` / `VerifyHSAMetadata` are debug CLI switches.
- Core V4 flow: `begin()` initializes `amdhsa.version`, target ID, optional `llvm.printf.fmts`, and kernel array; `emitKernel()` filters to `AMDGPU_KERNEL` / `SPIR_KERNEL`, collects kernel props, name/symbol, language, attrs, args; `end()` optionally dumps/verifies.
- Metadata shaping: `getAccessQualifier`, `getAddressSpaceQualifier`, `getValueKind`, `getTypeName`, and `getWorkGroupDimensions` convert LLVM IR types/attrs/metadata into schema fields like `.value_kind`, `.address_space`, `.vec_type_hint`, `.reqd_workgroup_size`.
- Kernel argument emission is split between visible args and ABI-hidden args. Visible args read function metadata keys such as `kernel_arg_name`, `kernel_arg_type`, `kernel_arg_base_type`, `kernel_arg_access_qual`, `kernel_arg_type_qual`; offsets are manually aligned and advanced.
- Hidden ABI differences are versioned. V4 emits older implicit args like `hidden_global_offset_*`, `hidden_printf_buffer` / `hidden_hostcall_buffer`, queue/completion/multigrid placeholders. V5 rewrites the hidden layout around block counts, group sizes, remainders, reserved gaps, heap/default queue/completion, dynamic LDS, aperture-dependent bases, and optional queue ptr. V6 adds `.cluster_dims`.
- `getHSAKernelProps()` bridges machine-level state into metadata: `GCNSubtarget`, `SIMachineFunctionInfo`, and `SIProgramInfo` provide kernarg sizing, LDS/scratch size, SGPR/VGPR/AGPR counts, spills, wavefront size, WGP mode, dynamic stack, and max workgroup limits. Some fields are delayed via `DelayedMCExprs`.
- Risks/study notes: schema is tightly coupled to code object version and stringly-typed IR metadata names; offset/alignment logic is ABI-sensitive; local-pointer `pointee_align` handling still has a `FIXME`; hidden-arg reserved-byte math in V5 is easy to drift from the actual ABI.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHSAMetadataStreamer.h`
- Purpose: declares the HSA metadata streaming interface and the versioned MsgPack implementations.
- `MetadataStreamer` is the abstract contract used by backend codegen: `begin`, `emitKernel`, `end`, and `emitTo`, plus protected version/attr/hidden-arg hooks for specialization.
- `MetadataStreamerMsgPackV4` owns the mutable document state: `HSAMetadataDoc` and `DelayedExprs`. It exposes the shared helpers used by all versions for kernel property/arg construction.
- `MetadataStreamerMsgPackV5` overrides only the version number, hidden-arg ABI, and kernel attrs; `MetadataStreamerMsgPackV6` further overrides version and attrs.
- `getRootMetadata()` / `getHSAMetadataRoot()` show the design assumption that the emitted payload is a single mutable MsgPack map rooted at `"amdhsa.*"` keys.
- Study note: the header makes the versioning strategy explicit: most schema generation is inherited, with only ABI/schema deltas overridden per code object version.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.cpp`
- Purpose: a small `ScheduleDAGMutation` that inflates certain data-edge latencies so the scheduler leaves more room for hardware wait hazards not modeled well by baseline scheduling data.
- Trigger conditions are narrow: it only runs when the subtarget reports `hasVALUMaskWriteHazard()` and the wave mode is Wave64.
- Main rule: for each VALU instruction, boost latency by `MaskLatencyBoost = 3` on non-control successor deps where the successor is also VALU and the dependency register is an SGPR.
- Special exclusions: `V_READLANE_B32` and `V_READFIRSTLANE_B32` are skipped even though they are VALU-class opcodes.
- Dependencies: `GCNSubtarget`, `SIInstrInfo::isVALU`, `SIRegisterInfo::isSGPRReg`, `MachineRegisterInfo`, and generic scheduler DAG APIs.
- Integration role: `createAMDGPUHazardLatencyDAGMutation()` is the factory the AMDGPU scheduler can plug in around instruction scheduling.
- Risks/study notes: this is intentionally heuristic, not a full hazard recognizer; a fixed multiplier may over/under-constrain some kernels, and the logic only reasons over explicit DAG deps and SGPR-typed registers.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.h`
- Purpose: public declaration for the hazard-latency DAG mutation factory.
- Surface area is intentionally minimal: only `createAMDGPUHazardLatencyDAGMutation(MachineFunction *)`.
- Integration note: this header is the scheduler hook point; all policy lives in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUIGroupLP.cpp`
- Purpose: implements a large instruction-scheduling mutation framework for AMDGPU “instruction-group low-pressure” scheduling, plus barrier-driven scheduling constraints and multiple MFMA/EXP/DS/VMEM interleave strategies.
- Global configuration: hidden CLI flags select solver behavior (`amdgpu-igrouplp-exact-solver`, cutoff, max branches, cost heuristic). These control whether conflicting candidate assignments are solved greedily or with exponential backtracking.
- Core model: `SchedGroupMask` classifies instruction families; `InstructionRule` is the extensible predicate layer; `SchedGroup` holds candidate/member `SUnit`s and can add artificial edges; `PipelineSolver` assigns ambiguous instructions to synchronized groups while minimizing “missed edges”.
- `SchedGroup::canAddMI()` is central classification logic. It handles normal instructions, bundled instructions, and inline asm with register-class heuristics to approximate VALU/SALU/MFMA/VMEM/DS/TRANS/LDSDMA behavior.
- `PipelineSolver` is the conflict resolver for instructions that fit multiple groups in the same sync pipeline. Cost is based on edges that cannot be inserted plus a miss penalty for omitting an instruction from a pipeline stage; `makePipeline()` finally materializes inter-group ordering edges.
- Strategy layer: `IGLPStrategy` abstracts policy. Implementations include `MFMASmallGemmOpt`, `MFMAExpInterleaveOpt`, `MFMAExpSimpleInterleaveOpt`, and `MFMASmallGemmSingleWaveOpt`. These build sync pipelines of `SchedGroup`s tuned for specific kernel shapes, mainly around MFMA-heavy GEMM/exponential patterns.
- `MFMAExpInterleaveOpt` is the most complex path. It first analyzes DAG structure (`analyzeDAG`) to infer counts/chains/enablement relationships, then creates phase-sensitive pipelines with many custom rules like `EnablesNthMFMAInChain`, `IsPipeExp`, `IsCvt`, `OccursAfterExp`, and predecessor/successor reachability constraints.
- `IGroupLPDAGMutation::apply()` scans the DAG in reverse for AMDGPU pseudo-instructions: `SCHED_BARRIER`, `SCHED_GROUP_BARRIER`, and `IGLP_OPT`. Barriers and IGLP are treated as mutually exclusive. Once groups are initialized, `PipelineSolver` adds the enforcing artificial edges.
- Barrier support: `addSchedBarrierEdges()` uses `invertSchedBarrierMask()` to block reordering of disallowed instruction classes across `SCHED_BARRIER`; `initSchedGroupBarrierPipelineStage()` creates fixed-size, sync-ID-tagged group stages around `SCHED_GROUP_BARRIER`.
- Integration role: this is an AMDGPU-specific augmentation to LLVM’s machine scheduler. The factory `createIGroupLPDAGMutation(AMDGPU::SchedulingPhase)` allows reentry in different phases (`Initial`, `PreRAReentry`, `PostRA`).
- Risks/study notes: behavior is highly heuristic and opcode-shape dependent; many rules rely on DAG reachability, `NodeNum`, and exact opcode patterns, so small IR/codegen changes can disable or distort a strategy. Several strategy counters are `static`, making phase/reuse behavior worth auditing carefully. The exact solver can blow up without the cutoff/branch guard, while the greedy solver may silently accept suboptimal or partially unmatched pipelines.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUIGroupLP.h`
- Purpose: declares the public scheduler-mutation API and the small ABI shared with pseudo-instruction producers.
- Important symbols: `AMDGPU::SchedulingPhase` encodes which scheduling pass is invoking the mutation; `IGLPStrategyID` defines the immediate values used by `IGLP_OPT` pseudo instructions.
- The factory `createIGroupLPDAGMutation(AMDGPU::SchedulingPhase)` is the sole external entry point into the large mutation framework implemented in the `.cpp`.
- Study note: this header is effectively the control-plane contract between instruction selection/pseudo emission and the scheduler mutation logic.
