## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/RegBankSelect.h`
- Purpose: declares the GlobalISel register-bank selection `MachineFunctionPass` that assigns generic virtual registers to target register banks, either `Fast` or `Greedy`, based on target-provided `RegisterBankInfo` mappings and repair costs.
- Important symbols: `RegBankSelect`, nested insertion-point model (`InsertPoint`, `InstrInsertPoint`, `MBBInsertPoint`, `EdgeInsertPoint`), repair planner `RepairingPlacement`, and cost model `MappingCost`. Public pass properties require `IsSSA` and `Legalized`, set `RegBankSelected`, and clear `NoPHIs`.
- Dependencies: tightly coupled to `MachineIRBuilder`, `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, and optimization remarks. Repair logic explicitly reasons about CFG splitting and block/edge frequencies.
- Integration role: this is a core GlobalISel mid-pipeline interface between legalization and later target-specific constrainting/selection; targets must supply `RegisterBankInfo::getInstrMapping`.
- Risks/invariants: materialization APIs assert heavily (`canMaterialize`, split-state invariants, insertion before PHIs / after terminators). Costing mixes local and non-local costs and can saturate; misuse around PHIs, edge splitting, or physical-register aliasing could silently skew mapping quality.
- Study notes: focus on `computeMapping`, `findBestMapping`, `tryAvoidingSplit`, and `applyMapping` as the decision pipeline; the header comment gives the intended greedy cost formula and repair-copy semantics.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Utils.h`
- Purpose: shared GlobalISel utility API spanning register-class constrainting, constant/value discovery, generic opcode helpers, vector splat recognition, simple constant folding, debug salvage, poison/undef reasoning, and cleanup helpers.
- Important symbols: constraint helpers (`constrainRegToClass`, `constrainOperandRegClass`, `constrainSelectedInstRegOperands`), constant discovery (`getIConstantVRegVal*`, `getFConstantVRegValWithLookThrough`, `getOpcodeDef`, `getDefIgnoringCopies`), split/extract helpers, `RegOrConstant`, `GIConstant`, `GFConstant`, and many predicate helpers like `isNullOrNullSplat`, `isConstantOrConstantVector`, `canCreatePoison`.
- Dependencies: depends on GlobalISel MIR concepts (`MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `GISelValueTracking`, `RegisterBankInfo`) plus analysis/reporting types such as `MachineOptimizationRemarkEmitter`.
- Integration role: this is the common utility surface consumed across legalization, combining, selection, and MIR cleanup; it centralizes small semantic queries that would otherwise be duplicated across passes.
- Risks/invariants: many helpers assume generic virtual registers, specific defining opcodes, or valid type relationships; callers must respect documented preconditions or expect null/`std::optional` failure. Several APIs deliberately look through copies/asserts/extensions, so they encode canonicalization assumptions important for optimization behavior.
- Study notes: the header is broad; best entry points are grouped by task: register constrainting, constant matching/folding, vector pattern recognition, dead-instruction erasure, and poison/undef classification.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMerge.h`
- Purpose: declares a module pass that merges global variables to improve code size / addressability, parameterized by `GlobalMergeOptions`.
- Important symbols: `GlobalMergeOptions` fields control offset threshold, minimum size, grouping by use, treatment of single-use, external globals, constant globals, aggressive constant merging, and `SizeOnly` mode. `GlobalMergePass` is an `OptionalPassInfoMixin`.
- Dependencies: uses `TargetMachine` and new-PM `Module`/`ModuleAnalysisManager`.
- Integration role: target-aware IR-level transformation intended to run early enough that codegen/asm emission can still see merged globals; comment notes it must run before `AsmPrinterPass::doInitialization`.
- Risks/invariants: heuristics are explicitly approximate (`FIXME` on offset inference and size heuristics). Option combinations materially change ABI/layout-sensitive behavior around external or constant globals, so downstream codegen/linker assumptions matter.
- Study notes: this header is mostly policy surface; behavior details will live in implementation and target-specific callers that populate `GlobalMergeOptions`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMergeFunctions.h`
- Purpose: declares a module-level function-merging facility driven by stable function hashes and cross-module metadata, aimed at binary-size reduction.
- Important symbols: `HashFunctionMode` (`Local`, `BuildingHashFuncion`, `UsingHashFunction`), `ParamLocs`/`ParamLocsVecTy`, core worker class `GlobalMergeFunc`, and new-PM wrapper `GlobalMergeFuncPass`. `MergingInstanceSuffix` is the naming convention for merged instances.
- Dependencies: depends on `llvm/CGData/StableFunctionMap.h`, `ModuleSummaryIndex`, `Module`, and pass-manager APIs.
- Integration role: designed as a two-round mechanism: analyze/build stable-function map, then emit or consume that map to create parameterized merged functions, relying on linker ICF for final deduplication.
- Risks/invariants: correctness depends on stable hashing plus accurate parameter-difference tracking. The merge mode is contextual (`initializeMergerMode`), and cross-module behavior implies sensitivity to summary/index availability and naming conventions.
- Study notes: important entry points are `analyze`, `emitFunctionMap`, and `merge`; the header comment is the clearest statement of the intended pipeline.

## `sources/llvm-project/llvm/include/llvm/CodeGen/HardwareLoops.h`
- Purpose: declares an IR `Function` pass for creating hardware loops, with optional forced behaviors for targets or testing.
- Important symbols: `HardwareLoopOptions` stores optional decrement, counter bitwidth, and booleans controlling force, PHI form, nested loops, and guarded loops, with fluent setters and simple boolean getters. `HardwareLoopsPass` wraps these options.
- Dependencies: only new-PM IR pass infrastructure is visible here.
- Integration role: configurable loop-lowering/formation pass that likely runs before backend lowering so targets with hardware loop support can exploit structured loop constructs.
- Risks/invariants: options are `std::optional`, so unset vs false is meaningful. Force knobs can override normal profitability or legality checks in the implementation.
- Study notes: the header exposes policy, not mechanics; focus on how pass pipelines construct `HardwareLoopOptions` and where forced flags are used.

## `sources/llvm-project/llvm/include/llvm/CodeGen/ISDOpcodes.h`
- Purpose: central declaration of SelectionDAG opcodes, condition codes, indexed-memory enums, and helper predicates/transforms used throughout DAG legalization, combining, selection, and lowering.
- Important symbols: enormous `ISD::NodeType` enum for target-independent DAG nodes; helper predicates like `isBitwiseLogicOp`, `isAbsOpcode`, vector-predication translation helpers, memory-mode enums (`MemIndexedMode`, `MemIndexType`, `LoadExtType`), and `CondCode` plus transforms such as `getSetCCInverse`, `getSetCCSwappedOperands`, `getSetCCOrOperation`.
- Dependencies: foundational codegen headers (`ValueTypes.h`, `Compiler.h`) plus VP opcode inclusion from `llvm/IR/VPIntrinsics.def`.
- Integration role: this is a core ABI-like header for SelectionDAG consumers and targets; opcode numbering and semantics shape matcher tables, legality, combines, and target lowering hooks.
- Risks/invariants: comments encode critical semantics: poison/undef behavior, chain/glue conventions, operand order, scalable-vector rules, and boolean-content expectations. Small helper APIs assume callers pass the correct opcode family; misuse would corrupt reasoning across the backend.
- Study notes: do not read linearly. Study by cluster: tokens/control flow, integer ops, FP/strict FP, vector ops/reductions, memory/atomics, and condition codes. The inline helpers near the bottom are the practical semantic adapters.

## `sources/llvm-project/llvm/include/llvm/CodeGen/IndirectBrExpand.h`
- Purpose: declares a required IR `Function` pass that expands indirect branches, target-aware via `TargetMachine`.
- Important symbols: `IndirectBrExpandPass`, constructor capturing `TargetMachine`, and `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: new-PM IR infrastructure and `TargetMachine`.
- Integration role: a backend preparation pass for targets/pipelines that need indirect branch forms normalized before later lowering or instrumentation.
- Risks/invariants: header exposes no policy knobs, so target behavior is fully implementation-defined. Because it rewrites control flow, downstream analyses/passes must rely on `PreservedAnalyses` accurately.
- Study notes: this is a thin declaration; the interesting research questions are where it sits in the pass pipeline and which indirect-branch forms it canonicalizes.

## `sources/llvm-project/llvm/include/llvm/CodeGen/IndirectThunks.h`
- Purpose: provides reusable infrastructure for inserting and populating machine-level thunk functions, commonly for security mitigations that rewrite indirect control-flow patterns.
- Important symbols: CRTP template `ThunkInserter<Derived, InsertedThunksTy>`, helper `createThunkFunction`, lifecycle hooks (`doInitialization`, `mayUseThunk`, `insertThunks`, `populateThunk`), and wrapper `ThunkInserterPass<...>`.
- Dependencies: mixes IR (`Module`, `IRBuilder`, `FunctionType`) and machine codegen (`MachineFunction`, `MachineModuleInfo`, `MachineFunctionPass`).
- Integration role: lets targets implement late codegen thunk insertion without a separate module pass, while still creating IR/MF stubs that later machine passes can see and populate.
- Risks/invariants: derived classes must honor naming via `getThunkPrefix`, create thunks exactly once as needed, and tolerate the two-phase lifecycle where a thunk IR/MF exists before its machine body is populated. Newly created thunk MFs are marked `NoVRegs`.
- Study notes: this header is mostly framework. The key design idea is deferred thunk population within a `MachineFunctionPass`, avoiding full-module late serialization.

## `sources/llvm-project/llvm/include/llvm/CodeGen/InitUndef.h`
- Purpose: declares a required machine pass `InitUndefPass`.
- Important symbols: only `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: new machine pass manager.
- Integration role: by name, likely initializes undefined machine values before later passes that require explicit defs, but the header intentionally exposes no mechanism.
- Risks/invariants: none visible beyond machine-pass preservation discipline.
- Study notes: this header is declaration-only; implementation is necessary to understand semantics.

## `sources/llvm-project/llvm/include/llvm/CodeGen/InlineAsmPrepare.h`
- Purpose: declares a required IR `Function` pass that prepares inline asm for code generation.
- Important symbols: `InlineAsmPreparePass::run`.
- Dependencies: new-PM IR pass infrastructure.
- Integration role: canonicalization/cleanup before backend lowering of inline assembly constructs.
- Risks/invariants: no public options; any transformation policy is hidden in the implementation.
- Study notes: only the pass boundary is visible here.

## `sources/llvm-project/llvm/include/llvm/CodeGen/InsertCodePrefetch.h`
- Purpose: declares a utility for naming code-prefetch targets.
- Important symbols: `getPrefetchTargetSymbolName(StringRef FunctionName, const UniqueBBID &BBID, unsigned CallsiteIndex)` returning `SmallString<128>`.
- Dependencies: `UniqueBBID`, `StringRef`, `SmallString`.
- Integration role: helper for instrumentation or prefetch-insertion logic that needs deterministic symbols per function/basic-block/callsite.
- Risks/invariants: naming stability matters for any consumer expecting reproducible symbol layout; the header documents the identifying tuple only.
- Study notes: simple helper; implementation will determine the exact symbol format.

## `sources/llvm-project/llvm/include/llvm/CodeGen/InterleavedAccess.h`
- Purpose: declares a target-aware IR `Function` pass for interleaved-access transformation.
- Important symbols: `InterleavedAccessPass`, constructor storing `TargetMachine`, and `run`.
- Dependencies: new-PM IR pass infrastructure plus `TargetMachine`.
- Integration role: likely rewrites vectorized interleaved memory patterns into target-friendly forms before codegen.
- Risks/invariants: optional-pass status suggests profitability/legality filtering; behavior depends on target hooks not visible here.
- Study notes: only the pass shell is visible; combine with implementation or pass-pipeline placement when tracing interleaved memory lowering.

## `sources/llvm-project/llvm/include/llvm/CodeGen/InterleavedLoadCombine.h`
- Purpose: declares a target-aware IR `Function` pass for combining interleaved loads.
- Important symbols: `InterleavedLoadCombinePass`, constructor taking `TargetMachine`, and `run`.
- Dependencies: new-PM IR infrastructure and target machine.
- Integration role: likely a canonicalization/combining pass around vector/interleaved load patterns, complementary to broader interleaved-access lowering.
- Risks/invariants: optional-pass nature implies target/profitability dependence; no exposed tuning knobs.
- Study notes: declaration-only; relationship with `InterleavedAccessPass` is implied by naming, not specified.

## `sources/llvm-project/llvm/include/llvm/CodeGen/IntrinsicLowering.h`
- Purpose: defines a small legacy-style helper object for lowering intrinsic calls to non-intrinsic IR/library forms where possible.
- Important symbols: `IntrinsicLowering` storing `DataLayout` and a `Warned` flag, `LowerIntrinsicCall(CallInst *)`, and static `LowerToByteSwap(CallInst *)`.
- Dependencies: `CallInst`, `DataLayout`.
- Integration role: supports frontends or backends that need intrinsic expansion without teaching every consumer about frontend-specific intrinsics.
- Risks/invariants: comment explicitly distinguishes intrinsics that must remain codegen-handled versus those safe to lower; lowering inserts code after the original call and deletes the call, so callers must tolerate in-place IR mutation.
- Study notes: narrow API, but semantically important for older or special-purpose lowering paths.

## `sources/llvm-project/llvm/include/llvm/CodeGen/JMCInstrumenter.h`
- Purpose: declares a required module pass `JMCInstrumenterPass`.
- Important symbols: `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: new-PM module infrastructure.
- Integration role: instrumentation pass at module scope; the header gives no further semantics beyond the name.
- Risks/invariants: none visible.
- Study notes: implementation is required to understand what “JMC” inserts or preserves.

## `sources/llvm-project/llvm/include/llvm/CodeGen/KCFI.h`
- Purpose: declares a required machine pass implementing kernel control-flow integrity.
- Important symbols: `MachineKCFIPass::run`.
- Dependencies: new machine pass manager.
- Integration role: machine-level CFI instrumentation/verification pass, likely placed late enough to see call targets and code layout constraints.
- Risks/invariants: CFI passes are correctness- and ABI-sensitive; header exposes no configuration, so policy lives elsewhere.
- Study notes: only the pass interface is visible here.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LatencyPriorityQueue.h`
- Purpose: declares a latency-oriented `SchedulingPriorityQueue` implementation for instruction scheduling.
- Important symbols: comparator `latency_sort`, queue class `LatencyPriorityQueue`, tracked data `NumNodesSolelyBlocking`, and core methods `push`, `pop`, `remove`, `scheduledNode`, plus helpers `AdjustPriorityOfUnscheduledPreds` and `getSingleUnscheduledPred`.
- Dependencies: `ScheduleDAG`, `SUnit`, and config macros for dump support.
- Integration role: scheduler heuristic plug-in prioritizing high-latency or sole-blocking nodes to reduce critical path length in basic-block scheduling.
- Risks/invariants: queue state depends on `SUnits` lifetime and repeated recomputation of `NumNodesSolelyBlocking`; `addNode` just resizes bookkeeping, so real prioritization occurs in push/pop/scheduled callbacks. `isBottomUp` is hardcoded false.
- Study notes: the interesting logic will be in the comparator and `scheduledNode` bookkeeping; the header already shows the heuristic’s two axes: latency height and sole-predecessor pressure.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LazyMachineBlockFrequencyInfo.h`
- Purpose: declares a legacy machine-function analysis pass that lazily materializes `MachineBlockFrequencyInfo` only when requested.
- Important symbols: `LazyMachineBlockFrequencyInfoPass`, owned cached analyses (`OwnedMBFI`, `OwnedMLI`, `OwnedMDT`), `calculateIfNotAvailable`, and `getBFI`.
- Dependencies: `MachineBlockFrequencyInfo`, `MachineLoopInfo`, `MachineDominatorTree`, `MachineFunctionPass`.
- Integration role: compatibility/performance helper for legacy PM consumers that may not always need MBFI; it can synthesize prerequisite analyses on demand.
- Risks/invariants: caches are mutable and tied to the current `MachineFunction *MF`; callers must not assume eager computation or availability of external analysis results. The header explicitly says this should be unnecessary in the new PM.
- Study notes: useful mainly for understanding legacy analysis plumbing and on-demand fallback behavior.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LexicalScopes.h`
- Purpose: declares data structures and analysis helpers for collecting lexical debug scopes from machine instructions and mapping them to scope trees and instruction ranges.
- Important symbols: `InsnRange`, node class `LexicalScope` (parent/children, ranges, DFS dominance numbering, inlined-at tracking), and manager `LexicalScopes` with maps for regular, inlined, and abstract scopes plus APIs like `scanFunction`, `findLexicalScope`, `getMachineBasicBlocks`, and `dominates`.
- Dependencies: debug metadata (`DILocalScope`, `DILocation`, `DISubprogram`, `DICompileUnit`), machine IR (`MachineFunction`, `MachineInstr`, `MachineBasicBlock`), and several LLVM ADT containers.
- Integration role: backend debug-info analysis that reconstructs lexical nesting and scope coverage after IR lowering, supporting later debug emission decisions.
- Risks/invariants: scope nodes require resolved debug metadata and non-`NoDebug` compile units; pointer stability is important, hence `unordered_map` use for value storage. Range opening/closing propagates to parents and relies on correct dominance checks.
- Study notes: pay attention to the separation between regular, inlined, and abstract scopes, and to how instruction ranges are accumulated via `openInsnRange`/`extendInsnRange`/`closeInsnRange`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LibcallLoweringInfo.h`
- Purpose: declares per-subtarget runtime-libcall selection state and corresponding new/legacy pass-manager analysis wrappers.
- Important symbols: `LibcallLoweringInfo` storing `RTLIB::LibcallImpl` choice per `RTLIB::Libcall`, query/set APIs, fallback `getMemcpyImpl`, module-scoped cache `LibcallLoweringModuleAnalysisResult`, new-PM `LibcallLoweringModuleAnalysis`, and legacy `LibcallLoweringInfoWrapper`.
- Dependencies: runtime-libcall metadata (`RuntimeLibcallInfo.h`, `RuntimeLibcalls.h`), `TargetSubtargetInfo`, `TargetMachine`, pass-manager APIs, and legacy `ImmutablePass`.
- Integration role: centralizes which concrete helper routine and calling convention backend lowering should use for each libcall on a given subtarget.
- Risks/invariants: cache key is `TargetSubtargetInfo *`; lifetime and identity must remain stable. Unsupported libcalls are represented explicitly, and `getMemcpyImpl` silently falls back to memmove if memcpy is unavailable.
- Study notes: this header is mostly policy/cache plumbing; the important semantic distinction is between abstract libcall IDs and chosen concrete `LibcallImpl`s.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LinkAllAsmWriterComponents.h`
- Purpose: forces linker retention/initialization of assembler-writer related components by referencing them from a global object constructor.
- Important symbols: anonymous-namespace `ForceAsmWriterLinking`, `llvm::getNonFoldableAlwaysTrue()`, and calls to `linkOcamlGCPrinter()` / `linkErlangGCPrinter()`.
- Dependencies: `BuiltinGCs.h` and `AlwaysTrue.h`.
- Integration role: build/link-time registration aid for tools like `llc` that rely on global registries populated by TU initialization.
- Risks/invariants: intentionally relies on side effects of global initialization and on the “non-foldable always true” trick to survive whole-program optimization. Inclusion of this header in multiple TUs still creates internal-linkage globals due to the anonymous namespace.
- Study notes: this is not algorithmic code; it is linker/registration scaffolding.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LinkAllCodegenComponents.h`
- Purpose: same pattern as above, but for core codegen components such as register allocators and DAG schedulers.
- Important symbols: anonymous-namespace `ForceCodegenLinking`, references to allocator factories (`createFastRegisterAllocator`, `createGreedyRegisterAllocator`, etc.) and scheduler factories (`createBURRListDAGScheduler`, `createDefaultScheduler`, etc.).
- Dependencies: `Passes.h`, `SchedulerRegistry.h`, `TargetMachine.h`, `AlwaysTrue.h`.
- Integration role: ensures target-independent codegen passes/registeries are linked into tools that depend on dynamic registration.
- Risks/invariants: side-effect/linker-retention pattern is deliberate and fragile by design; correctness depends on these factory references staying sufficient to pull in registration globals.
- Study notes: useful when tracing why otherwise “unused” pass implementations still end up in binaries.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugValuesPass.h`
- Purpose: declares a machine-function pass wrapper for live debug values processing in the new PM.
- Important symbols: `LiveDebugValuesPass`, constructor flag `ShouldEmitDebugEntryValues`, `run`, and `printPipeline`.
- Dependencies: machine pass manager and `raw_ostream`.
- Integration role: pass-pipeline surface for preserving/propagating variable location info after register allocation and other MIR transformations.
- Risks/invariants: the constructor flag affects emitted debug-entry values, which can change debug-info fidelity/size. No other policy is visible here.
- Study notes: compare with `LiveDebugVariables.h`; this pass is the pipeline-facing hook, while `LiveDebugVariables` is the analysis/state container.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugVariables.h`
- Purpose: declares analysis/state for tracking source-level variable locations through register allocation, removing old `DBG_VALUE`s and re-emitting updated ones later.
- Important symbols: `LiveDebugVariables` with opaque `LDVImpl`, main APIs `analyze`, `splitRegister`, `emitDebugValues`, `releaseMemory`, plus legacy wrapper `LiveDebugVariablesWrapperLegacy`, new-PM `LiveDebugVariablesAnalysis`, and `LiveDebugVariablesPrinterPass`.
- Dependencies: `MachineFunction`, `LiveIntervals`, `VirtRegMap`, machine/new PM pass infrastructure.
- Integration role: bridges pre-RA virtual-register debug locations to post-RA physical or rewritten locations, coordinated with interval splitting and VRM renaming.
- Risks/invariants: correctness depends on being kept in sync with live interval updates, especially `splitRegister`. The analysis advertises `TracksDebugUserValues` as a machine-function property, so pass ordering/preservation matters.
- Study notes: conceptually, `analyze` ingests old debug state, `splitRegister` mirrors allocator changes, and `emitDebugValues` materializes final `DBG_VALUE`s.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveInterval.h`
- Purpose: foundational liveness representation for registers/stack slots, defining SSA-style live ranges, value numbers, subregister subranges, and bulk-update/query helpers used across register allocation and coalescing.
- Important symbols: `VNInfo`, `LiveQueryResult`, `LiveRange::Segment`, `LiveRange`, `LiveInterval` with nested `SubRange`, `LiveRangeUpdater`, and `ConnectedVNInfoEqClasses`.
- Dependencies: `SlotIndexes`, `LaneBitmask`, `MachineRegisterInfo`, `LiveIntervals`, coalescer support, and many LLVM ADTs.
- Integration role: this is one of the backend’s core data-model headers; nearly every serious MIR liveness, coalescing, splitting, and RA algorithm depends on these types and invariants.
- Risks/invariants: segments are half-open `[start,end)`, ordered, and tied to `VNInfo` defs; many APIs assume non-empty ranges, valid slot ordering, or non-active `segmentSet`. Subregister refinement and dead/PHI defs are subtle, especially around `read-undef` and lane masks.
- Study notes: break study into layers: `VNInfo` semantics, `LiveRange` segment management/querying, `LiveInterval` subrange modeling, then helpers for bulk edits and connected-component splitting. The inline comments around `Query`, `extendInBlock`, and subrange refinement are especially dense and important.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalCalc.h`
- Purpose: declares `LiveIntervalCalc`, a specialization of `LiveRangeCalc` for constructing and extending `LiveInterval` liveness for registers and stack slots.
- Important symbols: private `extendToUses` overload handling lane masks and optional parent `LiveInterval`, public `createDeadDefs`, `calculate`, and `constructMainRangeFromSubranges`.
- Dependencies: `LiveRangeCalc`, `LiveInterval`, `MachineDomTreeNode`, and subregister lane-mask concepts.
- Integration role: procedural builder/mutator for the `LiveInterval` data model, likely used by `LiveIntervals` analysis and related repair/recompute code.
- Risks/invariants: comments make SSA dominance requirements explicit; subrange extension must account for `read-undef` defs and lane-specific liveness, which is easy to get wrong. `constructMainRangeFromSubranges` expects an empty main range beforehand.
- Study notes: this header is a thin algorithm declaration layer atop `LiveInterval`; understanding it depends on the liveness semantics defined there.

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalUnion.h`
- Purpose: declares a union data structure for live segments from multiple live intervals, used to model interference/coalescing classes or physical-register occupancy.
- Important symbols: `LiveIntervalUnion`, underlying `IntervalMap<SlotIndex, const LiveInterval *>`, mutation APIs `unify`, `extract`, `clearAllSegmentsReferencing`, nested interference `Query`, and `Array` for per-regunit unions.
- Dependencies: `IntervalMap`, `LiveInterval`, `SlotIndexes`, `TargetRegisterInfo`; debug-only verification uses `SparseBitVector`.
- Integration role: key support structure for register allocators and coalescers that need fast overlap tests against sets of already-assigned intervals.
- Risks/invariants: the union expects constituent intervals to be disjoint “strong candidates for coalescing”; violations likely require value-based interference handling not expressed here. Query caching is keyed by a union `Tag`, so stale-tag misuse would yield wrong reuse.
- Study notes: focus on the two usage modes: whole-union mutation (`unify`/`extract`) and query-side interference detection (`checkInterference`, `interferingVRegs`). The `Array` wrapper shows intended scaling to regunits.
