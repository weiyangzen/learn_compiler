## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.cpp`
- Purpose: computes per-`MachineFunction` AMDGPU resource usage metadata: VGPR/AGPR/SGPR counts, VCC/flat scratch usage, private/callee segment sizes, named barriers, recursion/indirect-call flags, and direct callee list.
- Key entry points: legacy `AMDGPUResourceUsageAnalysisWrapperPass::runOnMachineFunction`, new-PM `AMDGPUResourceUsageAnalysis::run`, and core `AMDGPUResourceUsageAnalysisImpl::analyzeResourceUsage`.
- Important configuration: hidden cl options `amdgpu-assume-external-call-stack-size` and `amdgpu-assume-dynamic-stack-object-size`; both default to conservative nonzero values, but are forced to `0` for code object v5+ / `AMDPAL` unless explicitly overridden.
- Register/resource logic: `UsesFlatScratch` is derived from `FLAT_SCR_*` liveness plus preloaded flat scratch init, then suppressed when all uses are implicit flat-instruction uses; `NumExplicitSGPR`/`NumAGPR`/`NumVGPR` come from `SIRegisterInfo`, with manual VGPR max scan when calls exist.
- Call handling: tracks known callees through a callee operand lookup, marks recursion when callee is absent or may recurse, treats declarations/unknown callees as indirect, and in non-object-linking mode pessimistically inflates callee scratch and enables VCC/flat scratch/dynamic-stack assumptions.
- Dependencies: `SIMachineFunctionInfo`, `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineFrameInfo`, `MachineRegisterInfo`, target/code-object utilities from AMDGPU headers.
- Integration role: feeds later metadata emission and occupancy/resource decisions; comments explicitly tie results to hardware register programming.
- Risks: manual VGPR scan ignores call/meta instructions by design and assumes unreachable special registers never appear; indirect-call/resource assumptions can materially change emitted metadata; object-linking mode intentionally shifts responsibility to the linker.
- Study notes: the most AMDGPU-specific behavior is around flat scratch suppression and callgraph pessimism; compare with callers that consume `SIFunctionResourceInfo` to see how these booleans alter final kernel descriptors.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.h`
- Purpose: declares the shared resource-usage result type plus both legacy and new-PM analysis wrappers.
- Core data model: `AMDGPUResourceUsageAnalysisImpl::SIFunctionResourceInfo` stores register counts, stack sizes, barrier count, callgraph/resource flags, and `SmallVector<const Function *> Callees`.
- Important symbols: `AMDGPUResourceUsageAnalysisImpl::analyzeResourceUsage`, `AMDGPUResourceUsageAnalysisWrapperPass`, and `AMDGPUResourceUsageAnalysis` with `AnalysisInfoMixin`.
- Dependencies: machine-pass infrastructure (`MachineFunctionPass`), pass manager (`PassManager.h`), and forward declarations for `MachineFunction`, `GCNTargetMachine`, `GCNSubtarget`.
- Integration role: provides a single result structure reused by both pass managers, which keeps downstream consumers independent of legacy/new-PM choice.
- Risks: result fields are raw counters/flags with no encapsulation, so downstream code must interpret combinations carefully; `Callees` only records direct known functions, not full closure.
- Study notes: read this first to understand the output contract, then map each field to the implementation logic in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteAGPRCopyMFMA.cpp`
- Purpose: post-register-allocation machine pass that rewrites MFMA chains from VGPR-backed pseudos to AGPR forms when that can remove bank-crossing copies and possibly free enough VGPR pressure to unspill values.
- Main engine: `AMDGPURewriteAGPRCopyMFMAImpl`, especially `tryFoldCopiesToAGPR`, `tryFoldCopiesFromAGPR`, `tryReassigningMFMAChain`, `recomputeRegClassExceptRewritable`, and `eliminateSpillsOfReassignedVGPRs`.
- Rewrite criterion: `isRewriteCandidate` requires MAI/MFMA instructions with an AGPR-form opcode available via `AMDGPU::getMFMASrcCVDstAGPROp`.
- Register-allocation dependencies: relies on `VirtRegMap`, `LiveRegMatrix`, `LiveIntervals`, `LiveStacks`, and `RegisterClassInfo`; it unassigns live intervals, probes AGPR interference, then reassigns and mutates reg classes/opcodes only after a successful full-chain recoloring.
- Copy patterns handled: `%mfma_vgpr -> COPY -> agpr` and `agpr -> COPY -> vgpr -> mfma`; loop-phi cases are explicitly deferred.
- Spill recovery: scans spill-slot live intervals for VGPR-class stack slots, rewrites pure spill instructions to copies into new virtual regs, recomputes/splits intervals, and removes the stack object if reassignment succeeds.
- Integration role: sits late enough to observe physical assignments and exact interference, effectively acting as a cleanup optimization after greedy allocation/spilling decisions.
- Risks: correctness depends on live interval / reg matrix consistency; the pass preserves these analyses but performs nontrivial mutation. Comments note incremental LI updates are missing, phi handling is incomplete, and ordering heuristics are simplistic.
- Configuration/observability: `DEBUG_COUNTER` can selectively gate rewrites; `STATISTIC` counts rewritten MFMAs; both legacy and new-PM forms are present.
- Study notes: the pass is easiest to understand as “recolor a transitive MFMA def/use island into AGPR if every member can move together, otherwise abandon”.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteOutArguments.cpp`
- Purpose: IR `FunctionPass` that converts eligible pointer out-arguments into extra struct-return components, leaving behind an inlineable stub with the old ABI shape.
- Eligibility logic: `getStoredType` walks uses through bitcasts and requires only simple stores of a single consistent type, with a hard `MaxUses` cap of 10; `getOutArgumentType` further restricts to pointer args in alloca/private address space unless `amdgpu-any-address-space-out-arguments` is enabled, excludes `byval`/`sret`, and enforces a size budget.
- Key configuration: hidden opts `amdgpu-any-address-space-out-arguments` and `amdgpu-max-return-arg-num-regs` (default 16 registers worth of returns).
- Transformation flow: collects return instructions, uses `MemoryDependenceResults::getPointerDependencyFrom` at each exit to find the defining out-store, removes replaceable stores, creates `F.body` with new struct return type, moves the original body there, then rebuilds the original function as a stub that calls the body and stores extracted return elements back into old out-args.
- Attribute handling: copies function attributes, strips incompatible return attrs (`SExt`, `ZExt`, `NoAlias`) from the new struct-return body, and marks the old function `AlwaysInline`.
- Dependencies: LLVM IR building/manipulation, `MemoryDependenceAnalysis`, AMDGPU calling-convention helpers.
- Integration role: makes GPU-friendly multiple-register returns available to ordinary C-style APIs before later cleanup passes like `DeadArgumentElimination` and SROA/inlining.
- Risks: very conservative aliasing/usage model; only exact last-store-at-return patterns are accepted. Stub keeps poison values for now-unused pointer args and depends on later passes to erase dead ABI baggage.
- Study notes: the pass rewrites the callee shape, not the callers directly; the temporary compatibility stub is central to keeping the transform local.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteUndefForPHI.cpp`
- Purpose: IR pass that replaces certain uniform PHIs merging one real value plus `undef` incoming values in structured divergent control flow, to preserve scalar-register liveness/correctness.
- Core routine: `rewritePHIs(Function&, UniformityInfo&, DominatorTree*)`.
- Matching rule: skips divergent PHIs, searches for a single unique non-undef incoming value, collects undef predecessors excluding loop backedges, requires the defining predecessor terminator to be divergent, and only rewrites if that dominating predecessor dominates the join block and all undef predecessors.
- Rewrite action: replaces all PHI uses with `UniqueDefinedIncoming` and erases the PHI.
- Dependencies: `UniformityAnalysis` and `DominatorTree`; intended only after structurization and `SIAnnotateControlFlow` as documented in the file comment.
- Integration role: supports a backend assumption that such join PHIs may be treated as uniform/scalar, particularly fixing the “pattern B” case where undef would otherwise let the scalar register be clobbered.
- Risks: loop-header join handling is explicitly incomplete and relies on prior CFG shaping; poison handling is mentioned conceptually, but the implementation checks `UndefValue` specifically in the visible code.
- Study notes: the introductory comment is essential here; the actual implementation is small, but the transform only makes sense in the structured-CFG + uniformity-analysis pipeline context.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSearchableTables.td`
- Purpose: TableGen source for several generated searchable tables used by the AMDGPU backend.
- Major table families:
  - `RsrcIntrinsics`: maps resource intrinsics to intrinsic id, resource-argument index, and image/non-image bit.
  - `Gfx9BufferFormat`, `Gfx10BufferFormat`, `Gfx11PlusBufferFormat`: encode format id, bits/component, component count, numeric format, and data format, with reverse `SearchIndex` lookups by `Format`.
  - `SourcesOfDivergence`: enumerates intrinsics treated as divergent sources.
  - `UniformIntrinsics`: enumerates intrinsics always treated as uniform.
  - `AMDGPUImageDMaskIntrinsicTable`: primary-key table for image dmask intrinsics.
- Important configuration/data: huge literal format tables distinguish GFX9, GFX10, and GFX11+ encodings; `multiclass Gfx10PlusBufferFormat` shares entries across GFX10 and GFX11+ where encodings match.
- Dependencies: TableGen `GenericTable`/`SearchIndex` machinery plus AMDGPU intrinsic lists defined elsewhere (`AMDGPUBufferIntrinsics`, `AMDGPUMFMAIntrinsics*`, etc.).
- Integration role: centralizes target-specific lookup data so C++ backend code can use generated search helpers rather than hand-maintained switches/maps.
- Risks: these tables are ABI/codegen sensitive. Wrong numeric encodings or misplaced divergence/uniform classifications can silently miscompile resource setup, format decoding, or uniformity reasoning.
- Study notes: this file is mostly declarative. The most useful reading pattern is to match table names like `lookupSourceOfDivergence` or `getGfx10BufferFormatInfo` with generated C++ consumers elsewhere.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.cpp`
- Purpose: implements AMDGPU-specific `SelectionDAGGenTargetInfo` customizations for node naming and verifier exceptions.
- Construction: `AMDGPUSelectionDAGInfo` is initialized from generated node metadata in `AMDGPUGenSDNodeInfo.inc`.
- `getTargetNodeName`: supplies names for AMDGPUISD opcodes that are not fully covered by generated `.td` node info, including manual cases like `WAVE_ADDRESS`, `MAD_*`, `BUILD_VERTICAL_VECTOR`, and R600-only nodes generated from AMDGPU enums.
- `verifyTargetNode`: suppresses generic verifier complaints for specific AMDGPU nodes (`IF`, `ELSE`, `LOOP`, `LDS`) whose operand/result types intentionally differ from the generic expectations.
- Dependencies: generated SDNode info include, `AMDGPUISD::NodeType` enum from the header/base include.
- Integration role: improves debug/readability of DAG dumps and keeps target DAG verification usable despite known target-specific typing exceptions.
- Risks: verifier exemptions are narrow but effectively whitelist mismatches; if node semantics change and this file is not updated, real issues may be masked or false positives may reappear.
- Study notes: useful when reading SelectionDAG dumps or investigating target-node verifier failures.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.h`
- Purpose: declares AMDGPU SelectionDAG target-info support and the AMDGPU-specific ISD opcode enum additions.
- Important symbols: `namespace AMDGPUISD { enum NodeType ... }` defines manual target DAG nodes beyond generated ones, and `class AMDGPUSelectionDAGInfo` overrides combine policy, node naming, and verification hooks.
- Notable policy: `disableGenericCombines` disables generic DAG combines at `-O0` specifically to preserve debuggability.
- Dependencies: `SelectionDAGTargetInfo.h` and generated `AMDGPUGenSDNodeInfo.inc`.
- Integration role: this is the contract layer between AMDGPU target lowering and LLVM SelectionDAG infrastructure.
- Risks: enum values start at `GENERATED_OPCODE_END`; ordering stability matters for consistent opcode identity across generated/manual code.
- Study notes: read alongside the `.cpp`; the header gives the list of custom opcodes worth recognizing in AMDGPU DAG traces.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSetWavePriority.cpp`
- Purpose: machine pass that temporarily raises wave priority for entry shaders until the last relevant VMEM-load region, then lowers it, aiming to help younger waves issue VMEM too.
- Main algorithm: computes per-MBB `MBBInfo` in post-order, tracking leading VALU count, whether a VMEM load is reachable with a sufficiently long following VALU sequence, and the last VMEM load in the block.
- Configuration: hidden cl option `amdgpu-set-wave-priority-valu-insts-threshold` (default 100) and optional function attribute `amdgpu-wave-priority-threshold` override the VALU threshold.
- Emitted instruction: `S_SETPRIO`, built by `BuildSetprioMI`, using high priority `3` at function entry and low priority `0` where control exits VMEM-reachable regions.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, CFG traversal utilities, machine pass infrastructure.
- Integration role: entry-function-only scheduling hint pass; it does not alter CFG semantics, just inserts scalar priority control instructions.
- Risks: heuristic ignores loop trip counts/backedges/branch probabilities beyond a simplified reachability model; lowering inside loops is a fallback when edge-splitting structure is unavailable.
- Study notes: the pass is best viewed as CFG-based placement around VMEM-load latency hiding, not as a full scheduler.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.cpp`
- Purpose: implements AMDGPU-specific module partitioning for parallel FullLTO codegen, with a graph/search model tuned to AMDGPU call/resource behavior rather than generic LLVM splitting.
- Major components:
  - cost analysis via `calculateFunctionCosts` using `TargetTransformInfo` code-size costs;
  - `SplitGraph` over functions with `DirectCall` and `IndirectCall` edges;
  - `SplitProposal` scoring partitions by total duplicated cost and largest-partition bottleneck;
  - `RecursiveSearchSplitting` exploring placement of dependency clusters across partitions.
- AMDGPU-specific graph behavior: kernels/entry functions are non-copyable graph roots; indirect-call edges are only followed from entry kernels because AMDGPU resource usage for indirect calls depends on all potentially callable functions.
- Important configuration knobs: search depth, “large function” merge thresholds, externalization toggles for globals/address-taken locals, DOT/summary outputs, and debug-only lock/proposal tracing.
- Externalization strategy: local functions with taken addresses, local globals, and local aliases are promoted to external+hidden to avoid invalid hidden undefined refs or duplicated initializers across partitions.
- Partition materialization: chosen `SplitProposal` drives `CloneModule`; functions are included per partition bitvector, aliases follow aliasees, and non-function globals are imported into the first non-empty module or conservatively duplicated when needed.
- Dependencies: `CallGraph`, `TargetTransformInfo`, cloning utilities, graph traits/DOT output, AMDGPU calling-convention helpers, and resource-usage assumptions encoded in the split graph rules.
- Integration role: last-stage module transformer that emits multiple linkable modules through a callback, intended for parallel backend execution.
- Risks: search is bounded but potentially exponential; proposal scoring is intentionally simple; correctness depends on graph abstraction being sufficient for all visibility/resource constraints. Indirect-call handling via metadata/CallGraph fallback is conservative and incomplete metadata parsing invalidates the optimistic path.
- Study notes: the file comment and `SplitGraph::buildGraph` explain the AMDGPU motivation best; the rest is mostly search and cloning mechanics around that model.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.h`
- Purpose: declares the new-PM `AMDGPUSplitModulePass` interface.
- Important symbols: constructor takes partition count `N` and a `ModuleCreationCallback` receiving each produced `std::unique_ptr<Module>`.
- Dependencies: `OptionalPassInfoMixin`, `function_ref`, and `Module` ownership utilities.
- Integration role: adapter layer exposing the splitter to the pass pipeline; actual algorithm lives entirely in the `.cpp`.
- Risks: callback-based API means ownership/consumption policy is outside the pass; the header itself does not enforce how many non-empty modules will actually be emitted.
- Study notes: minimal surface area; almost all interesting behavior is implementation-side.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.cpp`
- Purpose: implements many AMDGPU subtarget policy queries used across codegen: occupancy, workgroup sizing, waves-per-EU, kernel argument sizing, metadata synthesis, and misc ABI helpers.
- Occupancy/workgroup logic: `getMaxLocalMemSizeWithWaveCount`, `getOccupancyWithWorkGroupSizes`, `getFlatWorkGroupSizes`, `getEffectiveWavesPerEU`, and related helpers reconcile requested attributes with hardware limits, LDS size, and workgroup-size ranges.
- ABI/metadata utilities: `getImplicitArgNumBytes`, `getExplicitKernArgSize`, `getKernArgSegmentSize`, `getExplicitKernelArgOffset`, and `makeLIDRangeMetadata` determine kernel argument layout and attach range metadata to workitem-id/local-size queries.
- Execution-property queries: `isSingleWavefrontWorkgroup`, `hasWavefrontsEvenlySplittingXDim`, `isMesaKernel`, `getMaxWorkitemID`, `isSingleLaneExecution`, `getAMDGPUDwarfFlavour`, and static `get` overloads for dispatching between `GCNSubtarget` and `R600Subtarget`.
- Important visible policy details:
  - invalid flat-work-group or waves-per-EU attributes fall back to defaults;
  - implicit arg bytes default to 256 for HSA code object v5+, else 56, unless Mesa or a function attr overrides;
  - `amdgpu-no-implicitarg-ptr` suppresses implicit-arg segment allocation entirely.
- Dependencies: AMDGPU attribute helpers, `SIMachineFunctionInfo`, target-machine/subtarget hierarchy, IR metadata builders, intrinsics enums.
- Integration role: central policy object consulted by many lowering/analysis passes; these routines encode target ABI and occupancy constraints rather than local pass heuristics.
- Risks: several routines use approximations or nuanced occupancy math; attribute parsing silently falls back to defaults on invalid requests, which is safe but easy to miss when debugging behavior.
- Study notes: this file is a backend policy hub. For any pass reasoning about LDS, waves, workgroup size, or kernarg layout, check here first.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.h`
- Purpose: declares the abstract AMDGPU base subtarget interface shared by GCN and R600 families.
- Important API groups:
  - workgroup/occupancy/waves APIs (`getFlatWorkGroupSizes`, `getWavesPerEU`, `getOccupancyWithWorkGroupSizes`, etc.);
  - OS/ABI helpers (`isAmdHsaOS`, `isMesaKernel`, implicit/explicit kernel arg sizing);
  - hardware/property getters (`getWavefrontSize`, LDS sizes, EUs/CU, feature getters from TableGen);
  - abstract target hooks (`getMaxWorkGroupsPerCU`, `getMin/MaxFlatWorkGroupSize`, `getWavesPerEUForWorkGroup`, `getMinWavesPerEU`).
- Important state: `TargetTriple`, hardware capability booleans, CU/EU counts, LDS sizes, wavefront log2, flat offset width.
- Integration role: common contract consumed broadly across AMDGPU backend analyses, lowering, and scheduling.
- Risks: comments expose subtle semantics, e.g. total LDS vs per-workgroup addressable LDS in WGP mode; callers must choose the right API. There is also a visible parameter typo `REquiresUniformYZ` in the declaration comment/signature area, but semantics are still clear.
- Study notes: the header is the best map of what the backend expects “subtarget policy” to answer, while `.cpp` shows the default/base implementations.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSwLowerLDS.cpp`
- Purpose: module pass that software-lowers LDS accesses to dynamically allocated global memory for AddressSanitizer-instrumented AMDGPU code, preserving packed LDS layout and adding redzone poisoning/instrumentation.
- High-level flow:
  - require module flag `nosanitize_address`;
  - gather transitive direct/indirect LDS uses per kernel;
  - create per-kernel software LDS globals/metadata tables;
  - rewrite kernel LDS accesses to offsets inside a malloc’d global buffer;
  - rewrite non-kernel LDS accesses via kernel-id-indexed base/offset tables;
  - optionally instrument newly created global-memory ops for ASan.
- Main data structures: `KernelLDSParameters`, `NonKernelLDSParameters`, `FunctionsAndLDSAccess`, and `AsanInstrumentInfo`.
- Important kernel-side symbols: `buildSwLDSGlobal`, `buildSwDynLDSGlobal`, `populateSwMetadataGlobal`, `populateLDSToReplacementIndicesMap`, `lowerKernelLDSAccesses`, `translateLDSMemoryOperationsToGlobalMemory`, `poisonRedzones`.
- ABI/config details:
  - hidden dyn LDS size is read from implicit arg slot `15` for code object v5+ only;
  - `amdgpu-lds-size` and `MD_absolute_symbol` metadata are updated on synthetic globals;
  - hidden option `amdgpu-asan-instrument-lds` controls post-lowering ASan reinstrumentation.
- Non-kernel integration: kernels accessing LDS indirectly get deterministic kernel IDs; generated base/offset tables let non-kernels map original LDS globals to the correct per-kernel software LDS buffer at runtime using `llvm.amdgcn.lds.kernel.id`.
- Dependencies: AMDGPU ASan/memory utilities, call graph, dominator-tree updater, intrinsic builders, debug info, target machine, AddressSanitizer common helpers.
- Integration role: specialized sanitizer support pass bridging AMDGPU LDS semantics with ASan’s global-memory instrumentation model.
- Risks: transform is complex and ABI-sensitive. It depends on prior ASan instrumentation, kernel hidden-arg conventions, deterministic global ordering, and accurate transitive LDS-use discovery. Dynamic LDS support is explicitly limited to CO v5+. The pass mutates CFGs, inserts malloc/free/barriers, and preserves dominator analyses only conditionally.
- Study notes: the file comment is effectively the design spec. Follow one kernel path first: synthetic LDS pointer global, metadata global, malloc in `{0,0,0}` workitem, barrier, replacement of addrspace(3) ops, free at exit.
