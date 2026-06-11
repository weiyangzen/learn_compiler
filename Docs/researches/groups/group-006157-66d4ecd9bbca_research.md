## `sources/llvm-project/llvm/include/llvm/Analysis/BlockFrequencyInfoImpl.h`
- Purpose: shared implementation of LLVM IR and Machine IR block-frequency analysis. It models control-flow execution as mass propagation plus loop scaling, then converts results into `BlockFrequency`/profile counts.
- Important symbols/config: `bfi_detail::BlockMass` (saturating fixed-point mass in `[0,1]`), `BlockFrequencyInfoImplBase` storage (`Freqs`, `Working`, `Loops`, `IsIrrLoopHeader`), `LoopData`/`WorkingData` packaging state, `Distribution`/`Weight` successor weighting, and CLI knobs `UseIterativeBFIInference`, `IterativeBFIMaxIterationsPerBlock`, `IterativeBFIPrecision`, `CheckBFIUnknownBlockQueries`.
- Dependencies/integration: consumes `BranchProbabilityInfo` and `LoopInfo`/`MachineLoopInfo`; uses `GraphTraits` numbering, `ScaledNumber`, and optional IR metadata `getIrrLoopHeaderWeight()`. `calculate()` is the top-level pipeline: RPOT init, loop init, loop mass, function mass, unwrap, optional iterative fixup, finalize.
- Risks: irreducible CFG handling is explicitly approximate and may fall back to iterative stationary-point inference; correctness depends on stable block numbering epochs; new blocks after analysis are handled specially in `setBlockFreq`, so stale queries/mutations are a sharp edge.
- Study notes: focus on the two phases: structural packaging (`initializeRPOT`, `initializeLoops`, `packageLoop`) and numeric propagation (`propagateMassToSuccessors`, `distributeMass`, `computeLoopScale`). The long file comment is effectively the algorithm spec.

## `sources/llvm-project/llvm/include/llvm/Analysis/BranchProbabilityInfo.h`
- Purpose: function analysis for edge probabilities in CFGs, normalized per predecessor block so outgoing probabilities sum to 1.
- Important symbols/config: `getEdgeProbability()` by successor index or destination block, `isEdgeHot()`, mutation helpers `setEdgeProbability`, `copyEdgeProbabilities`, `swapSuccEdgesProbabilities`, and `getBranchProbStackProtector()`. Storage is compact: flat `Probs` plus per-block `EdgeStarts`.
- Dependencies/integration: built from `Function`, `LoopInfo`, optionally `TargetLibraryInfo`, `DominatorTree`, `PostDominatorTree`; consumed directly by BFI, CFG printers, and transforms updating CFG edge weights.
- Risks: probabilities are attached to successor positions, so CFG rewrites that reorder successors must update BPI carefully; the header documents heuristic fallbacks when profile data is absent or overridden by unreachable-edge logic.
- Study notes: the three-stage comment is the key design summary: profile translation, propagated block weights, then local heuristics.

## `sources/llvm-project/llvm/include/llvm/Analysis/CFG.h`
- Purpose: grab-bag of CFG analysis helpers over `BasicBlock`/`Instruction`, including backedge discovery, critical-edge checks, reachability, irreducibility detection, coroutine-special-case edges, and `canReturn`.
- Important symbols: `FindFunctionBackedges`, `GetSuccessorNumber`, `isCriticalEdge`, three `isPotentiallyReachable*` variants, template `containsIrreducibleCFG`, `isPresplitCoroSuspendExitEdge`, `canReturn`.
- Dependencies/integration: uses `GraphTraits`, `DominatorTree`, `LoopInfo`, `CycleInfo`; these helpers are shared by optimization, legality, instrumentation, and CFG analysis code.
- Risks: reachability routines are conservative by contract and may return true when uncertain; `containsIrreducibleCFG()` assumes valid RPO traversal and up-to-date loop info, so stale analyses can misclassify CFG shape.
- Study notes: `containsIrreducibleCFG()` is the most algorithmic piece here: it flags any visited backedge not justified by loop-header ancestry in `LI`.

## `sources/llvm-project/llvm/include/llvm/Analysis/CFGPrinter.h`
- Purpose: external interface for CFG viewer/printer passes and DOT graph traits for function CFG visualization.
- Important symbols/config: passes `CFGViewerPass`, `CFGOnlyViewerPass`, `CFGPrinterPass`, `CFGOnlyPrinterPass`; `DOTFuncInfo` bundles `Function`, optional `BFI`/`BPI`, heat/edge-weight toggles, `ModuleSlotTracker`, and optional node-ID formatter.
- Dependencies/integration: depends on `BlockFrequencyInfo`, `BranchProbabilityInfo`, heat coloring utilities, IR CFG traits, DOT graph support. `DOTGraphTraits<DOTFuncInfo *>` formats node labels, branch labels, tooltips, heat coloring, and optional raw edge weights from profile metadata.
- Risks: visualization output changes with optional analyses present/absent; raw edge-weight display mixes normalized BPI percentages with scaled frequency-derived “W:” values, which can be misread as exact counts.
- Study notes: `CompleteNodeLabelString()` shows how LLVM prettifies block bodies for DOT output; `getEdgeAttributes()` is where CFG visualization becomes profile-aware.

## `sources/llvm-project/llvm/include/llvm/Analysis/CFGSCCPrinter.h`
- Purpose: declares a printer pass that emits SCC information for a function CFG.
- Important symbols: `CFGSCCPrinterPass` with `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: lightweight new-pass-manager interface only; implementation is elsewhere.
- Risks: header provides no behavior details, so consumers need the `.cpp` for output semantics.
- Study notes: this is just pass surface area, useful mainly for pass-pipeline discovery.

## `sources/llvm-project/llvm/include/llvm/Analysis/CGSCCPassManager.h`
- Purpose: core new-pass-manager infrastructure for traversing and mutating call-graph SCCs in post-order using `LazyCallGraph`.
- Important symbols/config: `CGSCCAnalysisManager`, `CGSCCPassManager`, `CGSCCUpdateResult` mutation channel, module/SCC/function analysis proxies, adaptors `ModuleToPostOrderCGSCCPassAdaptor` and `CGSCCToFunctionPassAdaptor`, rerun control `ShouldNotRunFunctionPassesAnalysis`, repeated devirtualization wrapper `DevirtSCCRepeatedPass`.
- Dependencies/integration: tightly coupled to `LazyCallGraph`, pass-manager templates, invalidation proxies, and function/module analysis managers. This is the glue enabling IPO passes to update graph structure while preserving pass ordering guarantees.
- Risks: graph mutation semantics are subtle; passes must report SCC/refinement changes through `CGSCCUpdateResult` or traversal/invalidation can go stale. The file also notes layering concerns around inliner history stored in `InlinedInternalEdges`.
- Study notes: the large comment is essential reading. The two key invariants are “sink downward as refined” and “enqueue in post-order including current entity”.

## `sources/llvm-project/llvm/include/llvm/Analysis/CMakeLists.txt`
- Purpose: generates public analysis-side tablegen output for target library info.
- Important symbols/config: `LLVM_TARGET_DEFINITIONS TargetLibraryInfo.td`, `tablegen(LLVM TargetLibraryInfo.inc -gen-target-library-info)`, `add_public_tablegen_target(analysis_gen)`.
- Dependencies/integration: build-time dependency between `TargetLibraryInfo.td` and generated `TargetLibraryInfo.inc`; makes generated data available as a public target for the analysis subsystem.
- Risks: very small but central build hook; if tablegen inputs or target wiring break, downstream analysis headers/sources depending on `TargetLibraryInfo.inc` fail.
- Study notes: this is a pure build-generation entry, not runtime logic.

## `sources/llvm-project/llvm/include/llvm/Analysis/CallGraph.h`
- Purpose: conservative module-level call graph analysis for legacy and new PM, including external-entry and external-call sentinel nodes.
- Important symbols: `CallGraph`, `CallGraphNode`, null-function external nodes (`ExternalCallingNode`, `CallsExternalNode`), mutators `removeFunctionFromModule`, `getOrInsertFunction`, `populateCallGraphNode`, `addToCallGraph`; `CallRecord` distinguishes abstract reference edges from real call-site edges via optional `WeakTrackingVH`.
- Dependencies/integration: built over IR `Module`/`Function`/`CallBase`, pass managers, and graph traits. Supports both analysis queries and in-place maintenance when transforms mutate functions.
- Risks: graph is a conservative superset, so clients must not treat absence/presence as exact call targets. Mutation APIs rely on reference-count bookkeeping (`NumReferences`) and require callers to keep nodes consistent before removing functions.
- Study notes: the null-node design is the main semantic trick; the graph intentionally models unknown callers and unknown callees separately.

## `sources/llvm-project/llvm/include/llvm/Analysis/CallGraphSCCPass.h`
- Purpose: legacy pass-manager base class for bottom-up passes over SCCs of the old `CallGraph`.
- Important symbols: `CallGraphSCCPass` lifecycle hooks (`doInitialization`, `runOnSCC`, `doFinalization`), `CallGraphSCC` wrapper over SCC node lists with `ReplaceNode`/`DeleteNode`, and `DummyCGSCCPass`.
- Dependencies/integration: legacy `Pass`/`PMStack` infrastructure and old `CallGraph`, not `LazyCallGraph`.
- Risks: legacy passes that mutate SCC membership must explicitly update SCC state or the pass manager may dereference stale pointers; this API coexists with newer CGSCC infrastructure, so mixing models needs care.
- Study notes: useful mainly when reading old interprocedural passes that have not migrated to the new pass manager.

## `sources/llvm-project/llvm/include/llvm/Analysis/CallPrinter.h`
- Purpose: declares DOT printer/viewer entry points for call graph visualization.
- Important symbols: new-PM passes `CallGraphDOTPrinterPass`, `CallGraphViewerPass`, plus legacy factory helpers `createCallGraphViewerPass()` and `createCallGraphDOTPrinterPass()`.
- Dependencies/integration: module-pass surface only; actual graph formatting lives elsewhere.
- Risks: no behavior contract beyond pass existence, so output expectations must come from implementation.
- Study notes: this header is mostly pass registration API.

## `sources/llvm-project/llvm/include/llvm/Analysis/CaptureTracking.h`
- Purpose: APIs for pointer-capture analysis over def-use chains, including whole-function, path-sensitive-before-instruction, and callback-driven traversals.
- Important symbols/config: `PointerMayBeCaptured` overloads, `CaptureResult`, `FindEarliestCapture`, `UseCaptureInfo`, abstract `CaptureTracker`, `DetermineUseCaptureKind`, and tunable exploration limit via `getDefaultMaxUsesToExploreForCaptureTracking()` / `MaxUsesToExplore`.
- Dependencies/integration: works with `Value`, `Use`, `Instruction`, `Function`, `DominatorTree`, `LoopInfo`, `CaptureComponents`/`ModRef`. It is foundational for aliasing, escape analysis, stack promotion, and transform legality checks.
- Risks: analysis intentionally gives up after too many uses and becomes conservative; comments explicitly exclude captures through based-on values or implicit global/external effects, so callers must understand the scope.
- Study notes: distinguish “direct use capture” vs “capture through returned derived value” via `UseCaptureInfo::{UseCC,ResultCC}`; the tracker API is the extensibility point.

## `sources/llvm-project/llvm/include/llvm/Analysis/CmpInstAnalysis.h`
- Purpose: utilities for reasoning about compare predicates and decomposing certain integer bit-test compares.
- Important symbols: `getICmpCode`/`getPredForICmpCode`, `predicatesFoldable`, `getFCmpCode`/`getPredForFCmpCode`, `DecomposedBitTest`, `decomposeBitTestICmp`, `decomposeBitTest`.
- Dependencies/integration: uses `CmpInst::Predicate`, `APInt`, `Type`, `Value`; typically consumed by InstCombine and other canonicalization/folding passes.
- Risks: predicate-code folding assumes sign compatibility except for equality cases; misuse can silently produce invalid predicate combinations. Bit-test decomposition is intentionally partial and gated by flags like `AllowNonZeroC` and `DecomposeAnd`.
- Study notes: the encoded predicate masks are the central trick; the file comment’s truth-table mapping is what enables boolean algebra on compares.

## `sources/llvm-project/llvm/include/llvm/Analysis/CodeMetrics.h`
- Purpose: compact cost/shape summary of code regions, mainly for inlining and duplication heuristics.
- Important symbols: `CodeMetrics` fields such as `exposesReturnsTwice`, `isRecursive`, `notDuplicatable`, `usesDynamicAlloca`, `Convergence`, `NumInsts`, `NumBBInsts`, `NumCalls`, `NumInlineCandidates`, `NumVectorInsts`, `NumRets`; analyzers `analyzeBasicBlock` and `collectEphemeralValues`.
- Dependencies/integration: relies on `TargetTransformInfo`, `AssumptionCache`, loops/functions, ephemeral-value filtering. Consumed by inliner-like profitability decisions.
- Risks: metrics are heuristic summaries, not semantic proofs; quality depends on `TTI` and on excluding ephemeral assumptions correctly.
- Study notes: treat this as a feature vector for heuristics rather than an analysis with strong invariants.

## `sources/llvm-project/llvm/include/llvm/Analysis/ConstantFolding.h`
- Purpose: declares constant-folding helpers beyond `ConstantExpr`, especially folds that need `DataLayout`, target library knowledge, or instruction context.
- Important symbols: global-offset query `IsConstantOffsetFromGlobal`, general folders `ConstantFoldInstruction`, `ConstantFoldConstant`, `ConstantFoldInstOperands`, compare/unary/binary/FP/cast/integer-cast/load/call-specific folders, denormal handling `FlushFPConstant`, math-side-effect query `isMathLibCallNoop`, byte-array/global readers, and lossless inverse-cast helpers with `PreservedCastFlags`.
- Dependencies/integration: heavily depends on IR constants/types/instructions, `DataLayout`, `TargetLibraryInfo`, intrinsic IDs. This is shared infrastructure for simplifiers, InstCombine, SCCP, global opt, etc.
- Risks: some folds are explicitly nondeterministic for NaN-like cases unless all uses are replaced; folding loads/calls is limited by semantic visibility, target env, and denormal modes. Callers must pass the right `Instruction`/function context for FP/environment-sensitive folds.
- Study notes: `ConstantFoldInstOperands` is the general entry point when an instruction shape is known but operand values are substituted.

## `sources/llvm-project/llvm/include/llvm/Analysis/ConstraintSystem.h`
- Purpose: small linear-inequality constraint system over IR values, apparently aimed at implication/feasibility checks.
- Important symbols: sparse `Entry` rows, `Constraints`, `Value2Index`, Fourier–Motzkin-based elimination helpers, row builders `addVariableRow`/`addVariableRowFill`, feasibility `mayHaveSolution`, implication `isConditionImplied`, and utility transforms `negate`, `negateOrEqual`, `toStrictLessThan`.
- Dependencies/integration: uses `Value*` identities, `DenseMap`, overflow-safe math helpers. It is a standalone arithmetic reasoning substrate rather than a pass.
- Risks: coefficients are `int64_t` and row variable IDs are `uint16_t`, so large systems or arithmetic overflow degrade behavior; overflow paths return empty vectors in helpers, which callers must treat carefully.
- Study notes: row encoding is `c0 >= v0*c1 + ...`, with constant term stored as variable id `0`; that nonstandard layout is the first thing to internalize.

## `sources/llvm-project/llvm/include/llvm/Analysis/CostModel.h`
- Purpose: declares a printer pass for cost-model results.
- Important symbols: `CostModelPrinterPass`.
- Dependencies/integration: new-PM function pass wrapper only; actual cost analysis is elsewhere.
- Risks: header is intentionally minimal, so it carries no algorithmic detail.
- Study notes: this is pass plumbing, not the cost model itself.

## `sources/llvm-project/llvm/include/llvm/Analysis/CtxProfAnalysis.h`
- Purpose: module analysis for contextual PGO profiles, plus utilities for profile-aware transformation and annotation.
- Important symbols/config: `PGOContextualProfile` storing `PGOCtxProfile`, per-function `FunctionInfo` indices, flatteners for flat and indirect-call profiles, mutation/visit APIs; `CtxProfAnalysis`, printer pass, `ProfileAnnotator`, and `AssignGUIDPass` with stable metadata-based GUID assignment.
- Dependencies/integration: relies on PGO contextual profile reader types, IR profile intrinsics (`InstrProf*`), `GlobalValue::GUID`, module/function pass managers. Supports IPO maintenance of context-sensitive profile data and indirect-call promotion candidate discovery.
- Risks: correctness depends on stable GUID/name mapping and on specialized-module state (`IsInSpecializedModule`); profile update APIs mutate contextual profile state and need coordinated use during transforms.
- Study notes: there are two layers here: profile storage/maintenance (`PGOContextualProfile`) and operational utilities (`ProfileAnnotator`, indirect-call promotion collection, GUID assignment).

## `sources/llvm-project/llvm/include/llvm/Analysis/CycleAnalysis.h`
- Purpose: pass-manager wrappers for `CycleInfo` analysis on LLVM IR.
- Important symbols: legacy `CycleInfoWrapperPass`, new-PM `CycleAnalysis`, printer `CycleInfoPrinterPass`, verifier `CycleInfoVerifierPass`.
- Dependencies/integration: built on `llvm/IR/CycleInfo.h` and both legacy/new pass managers.
- Risks: no algorithm here; validity depends entirely on underlying `CycleInfo` staying synchronized with CFG mutations.
- Study notes: useful when tracing which passes require or print generic cycle structure instead of loop structure.

## `sources/llvm-project/llvm/include/llvm/Analysis/DDG.h`
- Purpose: defines the Data Dependence Graph abstraction, node/edge taxonomy, graph builder, printers/analysis passes, and graph traits.
- Important symbols: node classes `DDGNode`, `RootDDGNode`, `SimpleDDGNode`, `PiBlockDDGNode`; edge class `DDGEdge` with `RegisterDefUse`, `MemoryDependence`, `Rooted`; generic `DependenceGraphInfo`; concrete `DataDependenceGraph`; builder `DDGBuilder`; loop analysis/printer passes.
- Dependencies/integration: built on `DirectedGraph`, `DependenceAnalysis`, `DependenceGraphBuilder`, loop-analysis infrastructure. It represents both register and memory dependences and compresses SCCs into pi-blocks.
- Risks: memory-dependence details are recomputed lazily from `DependenceInfo` rather than stored, so repeated queries may be costly; node merging/simplification rules depend on builder policy and same-basic-block constraints.
- Study notes: understand the abstraction hierarchy first: fine-grained instruction nodes, optional merged nodes, then pi-blocks for SCC condensation. The root node guarantees graph reachability for traversals.

## `sources/llvm-project/llvm/include/llvm/Analysis/DDGPrinter.h`
- Purpose: DOT printer interface and graph-trait customization for visualizing DDGs.
- Important symbols: `DDGDotPrinterPass`, `DOTGraphTraits<const DataDependenceGraph *>`, node/edge label and attribute hooks, node hiding for pi-block members.
- Dependencies/integration: depends directly on `DDG.h` and DOT graph support. Uses detailed dependence strings from `DataDependenceGraph` when in verbose mode.
- Risks: verbose edge labels can expose expensive recomputed dependence information; hidden-node policy means raw node iteration and rendered graph structure differ when pi-blocks exist.
- Study notes: the simple vs verbose split mirrors LLVM’s common graph-view pattern and is useful when correlating textual DDG dumps with DOT output.

## `sources/llvm-project/llvm/include/llvm/Analysis/DOTGraphTraitsPass.h`
- Purpose: reusable templates for building view/print passes for arbitrary `GraphTraits`-compatible analyses in both new and legacy PMs.
- Important symbols: `DefaultAnalysisGraphTraits`, `DOTGraphTraitsViewer`/`Printer`, legacy wrapper variants for function/module passes, helpers `viewGraphForFunction`, `printGraphForFunction`, `WriteDOTGraphToFile`, filename dedup helper `shortenFileName`, and global `nameObj`.
- Dependencies/integration: sits atop `CFGPrinter.h`, `GraphWriter`, filesystem utilities, pass managers, and specialized `DOTGraphTraits<GraphT>`.
- Risks: `nameObj` is a global static unordered set, so filename deduplication is process-global and non-thread-isolated; output paths are current-working-directory relative. The templates assume correct `DOTGraphTraits` specializations exist for `GraphT`.
- Study notes: this header is the generic DOT pass factory layer used by several concrete graph printers.

## `sources/llvm-project/llvm/include/llvm/Analysis/DXILMetadataAnalysis.h`
- Purpose: analysis wrappers for extracting DXIL module metadata such as versions, shader profile, validator version, and entry properties.
- Important symbols: `dxil::EntryProperties`, `dxil::ModuleMetadataInfo`, new-PM `DXILMetadataAnalysis`, printer pass, and legacy `DXILMetadataAnalysisWrapperPass`.
- Dependencies/integration: depends on DXIL target triples/version tuples and module/function pass infrastructure; serves HLSL/DXIL backends and diagnostics.
- Risks: metadata is summarized into a compact struct, so consumers needing raw metadata nodes must look elsewhere. Accuracy depends on module metadata conventions matching DXIL expectations.
- Study notes: the main payload is `ModuleMetadataInfo::EntryPropertyVec`, which captures per-entry shader-stage/thread/wave properties.

## `sources/llvm-project/llvm/include/llvm/Analysis/DXILResource.h`
- Purpose: rich DXIL/HLSL resource analysis layer covering target extension types, resource type classification, resource instance extraction, binding analysis, and legacy/new-PM wrappers.
- Important symbols: target extension wrappers (`RawBufferExtType`, `TypedBufferExtType`, `TextureExtType`, `MSTextureExtType`, `FeedbackTextureExtType`, `CBufferExtType`, `SamplerExtType`, `AnyResourceExtType`, `LayoutExtType`, `PaddingExtType`); semantic summaries `dxil::ResourceTypeInfo` and `dxil::ResourceInfo`; maps/analyses `DXILResourceTypeMap`, `DXILResourceMap`, `DXILResourceBindingInfo` and their passes.
- Dependencies/integration: depends on HLSL binding logic, DXIL ABI enums, IR target extension types, module metadata, `DataLayout`, and call-based resource creation patterns. It bridges frontend-emitted DXIL resource handles/bindings to backend-consumable structured metadata.
- Risks: much of the analysis hinges on recognizing specific resource-binding call patterns and target extension type parameters; ambiguous handle provenance can produce multiple candidate `ResourceInfo`s. Binding overlap and counter-direction analysis are explicitly tracked because they can be invalid or unresolved.
- Study notes: there are three conceptual layers: type decoding (`DXILResourceTypeMap`), concrete resource instance discovery (`DXILResourceMap`), and register-space allocation/conflict analysis (`DXILResourceBindingInfo`).
