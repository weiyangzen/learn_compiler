## `sources/llvm-project/llvm/lib/Analysis/BlockFrequencyInfoImpl.cpp`
- Purpose: core implementation for block frequency inference from CFG structure, branch weights, and loop packaging. It converts local mass propagation into final integer `BlockFrequency` values.
- Important symbols/config:
  - `BlockMass`: fixed-point probability mass wrapper with `toScaled()`, `print()`, and full/empty semantics.
  - `Distribution`: accumulates successor weights, merges duplicate targets, normalizes into 32-bit-safe weights.
  - `DitheringDistributer`: splits mass across successors with rounding error carried forward.
  - `BlockFrequencyInfoImplBase::{addToDist, distributeMass, computeLoopScale, unwrapLoops, finalizeMetrics}`: main analysis pipeline.
  - Hidden CLI flags: `check-bfi-unknown-block-queries`, `use-iterative-bfi-inference`, `iterative-bfi-max-iterations-per-block`, `iterative-bfi-precision`.
  - `IrreducibleGraph` and helpers detect/package irreducible loop SCCs and multi-header loop behavior.
- Dependencies: `BranchProbability`, `ScaledNumber`, `APInt`, `DenseMap`, `SCCIterator`, function entry-count APIs, plus loop/package state defined in the corresponding header.
- Integration role: downstream consumers query `getBlockFreq()`, floating frequencies, profile counts, and irreducible-loop header flags; this is the engine behind `BlockFrequencyAnalysis`.
- Risks:
  - Behavior is sensitive to loop simplification; file header explicitly expects simplified loops.
  - Weight normalization saturates on overflow and rounds aggressively to fit 32 bits.
  - Infinite loops use an arbitrary fallback scale, which is intentional but approximate.
  - Irreducible handling has guarded assertions for unsupported control-flow shapes.
- Study notes: follow the dataflow in order: build `Distribution` per node, classify edges as local/backedge/exit, accumulate loop backedge mass, compute loop scale from exit mass, then unwrap packaged loops and convert scaled frequencies to integers.

## `sources/llvm-project/llvm/lib/Analysis/BranchProbabilityInfo.cpp`
- Purpose: computes branch edge probabilities using metadata first, then structural/semantic heuristics when profile data is absent.
- Important symbols/config:
  - Legacy pass registration: `BranchProbabilityInfoWrapperPass`; new PM entry: `BranchProbabilityAnalysis`.
  - Heuristic constants/tables: loop branch weights (`LBH_*`), unreachable probability (`UR_TAKEN_PROB`), pointer/zero/libcall/FP compare tables.
  - `BlockExecWeight`: absolute execution weight lattice for unreachable/noreturn/unwind/cold/default blocks.
  - `BPIConstruction`: internal builder coordinating SCC info, estimated block/loop weights, and heuristic application.
  - `SccInfo`: detects irreducible SCCs and classifies SCC headers/exiting blocks.
  - `calcMetadataWeights`, `calcEstimatedHeuristics`, `calcPointerHeuristics`, `calcZeroHeuristics`, `calcFloatingPointHeuristics`: ordered rule stack.
- Dependencies: `LoopInfo`, `DominatorTree`, `PostDominatorTree`, `TargetLibraryInfo`, CFG iterators, constant folding helpers, branch weight metadata.
- Integration role: feeds `BlockFrequencyInfo`, CFG printers, hot-edge queries, and any optimization needing branch bias. Also supports both legacy and new pass managers.
- Risks:
  - Heuristic ordering matters; metadata fully overrides later heuristics except unreachable-path clamping.
  - SCC handling assumes irreducible SCCs are not nested.
  - Estimated loop weights are propagated via max-successor weight, which is intentionally approximate.
  - Scaling to 32-bit totals may perturb fine-grained ratios.
- Study notes: the most important control path is `calculate()`: estimate block/loop weights first, then walk blocks in post-order and apply heuristics in priority order until one succeeds.

## `sources/llvm-project/llvm/lib/Analysis/CFG.cpp`
- Purpose: shared CFG utilities for backedge detection, critical-edge checks, reachability queries, returnability, and coroutine-specific edge classification.
- Important symbols/config:
  - `DefaultMaxBBsToExplore` CLI option bounds reachability search cost.
  - `FindFunctionBackedges`: iterative DFS with explicit stack and `VisitState`.
  - `isCriticalEdge`: both successor-index and destination-block overloads, with `AllowIdenticalEdges`.
  - `isReachableImpl`: core bounded search used by public reachability APIs; exploits `DominatorTree`, `LoopInfo`, and `CycleInfo` shortcuts.
  - `canReturn`, `basicBlockCanReturn`, `instructionDoesNotReturn`.
  - `isPresplitCoroSuspendExitEdge`: special-case coroutine CFG check.
- Dependencies: `LoopInfo`, `CycleAnalysis`, `DominatorTree`, coroutine intrinsics, CFG successor/predecessor helpers.
- Integration role: low-level helper layer reused by analyses such as capture tracking and any pass needing cheap reachability or loop-edge classification.
- Risks:
  - Reachability is conservative when exploration limit is hit: returns `true`.
  - Loop/cycle shortcuts are disabled or weakened when exclusion sets create “holes”.
  - `canReturn` explicitly does not handle recursion.
- Study notes: `isPotentiallyReachable` has multiple fast paths before falling back to bounded graph walk; understanding those shortcuts explains most behavior.

## `sources/llvm-project/llvm/lib/Analysis/CFGPrinter.cpp`
- Purpose: emits/view DOT CFGs, optionally annotated with block frequency heat and branch probability weights.
- Important symbols/config:
  - CLI flags: `cfg-func-name`, `cfg-dot-filename-prefix`, `cfg-hide-unreachable-paths`, `cfg-hide-deoptimize-paths`, `cfg-hide-cold-paths`, `cfg-heat-colors`, `cfg-raw-weights`, `cfg-weights`.
  - `writeCFGToDotFile()` and `viewCFG()` construct `DOTFuncInfo` and dispatch to `WriteGraph`/`ViewGraph`.
  - `DOTFuncInfo`: carries `Function`, optional `BFI`/`BPI`, max frequency, and lazy `ModuleSlotTracker`.
  - Passes: `CFGViewerPass`, `CFGOnlyViewerPass`, `CFGPrinterPass`, `CFGOnlyPrinterPass`.
  - `DOTGraphTraits<DOTFuncInfo *>::computeDeoptOrUnreachablePaths` and `isNodeHidden`.
- Dependencies: `BlockFrequencyAnalysis`, `BranchProbabilityAnalysis`, DOT graph support, module slot tracking, post-order CFG traversal.
- Integration role: debugging/visualization front-end for CFG-related analyses; also hooks into `Function::viewCFG*` debugger helpers.
- Risks:
  - Hidden-path computation is structural and based only on visible termination/deopt conditions here.
  - Cold-path hiding divides by entry frequency; relies on BFI being available and meaningful.
  - Output filenames are directly derived from function names/prefixes.
- Study notes: the file is mostly orchestration; the actual node formatting is delegated to `DOTGraphTraits` and `CompleteNodeLabelString`.

## `sources/llvm-project/llvm/lib/Analysis/CFGSCCPrinter.cpp`
- Purpose: prints CFG SCCs for a function in postorder.
- Important symbols/config:
  - Single pass: `CFGSCCPrinterPass::run`.
  - Uses `scc_iterator<Function *>` and emits numbered SCCs, with self-loop annotation when `size()==1 && hasCycle()`.
- Dependencies: CFG SCC iterator utilities and operand printing on `BasicBlock`.
- Integration role: lightweight debugging/inspection pass for CFG cyclic structure.
- Risks: output is diagnostic only; no filtering or formatting beyond basic SCC membership.
- Study notes: useful as a minimal example of LLVM SCC traversal over CFGs.

## `sources/llvm-project/llvm/lib/Analysis/CGSCCPassManager.cpp`
- Purpose: new-pass-manager infrastructure for running analyses/transforms over `LazyCallGraph::SCC` and `RefSCC` structures while tracking graph mutation, SCC refinement, merging, and cross-manager invalidation.
- Important symbols/config:
  - CLI flag: `abort-on-max-devirt-iterations-reached`.
  - Template specialization: `PassManager<LazyCallGraph::SCC,...>::run`.
  - `ModuleToPostOrderCGSCCPassAdaptor::run`: top-level module-to-CGSCC traversal with `RCWorklist`, `CWorklist`, `InvalidSCCSet`, `CGSCCUpdateResult`.
  - `DevirtSCCRepeatedPass`: repeats a pass while indirect calls become direct.
  - `CGSCCToFunctionPassAdaptor`: runs function passes over functions within an SCC and updates the call graph if needed.
  - Proxy/invalidation machinery:
    - `CGSCCAnalysisManagerModuleProxy`
    - `FunctionAnalysisManagerCGSCCProxy`
    - `updateNewSCCFunctionAnalyses`
  - Graph update helpers:
    - `incorporateNewSCCRange`
    - `updateCGAndAnalysisManagerForPass`
    - exported wrappers `updateCGAndAnalysisManagerForFunctionPass` / `...ForCGSCCPass`.
- Dependencies: `LazyCallGraph`, all pass manager/proxy abstractions, preserved-analysis sets, instrumentation, IR instruction scanning, value handles.
- Integration role: backbone of the modern CGSCC pipeline; ensures transforms that mutate calls/ref edges preserve coherent SCC traversal and analysis caches.
- Risks:
  - Correctness depends on precise updates to `CGSCCUpdateResult`, invalidated SCC sets, and proxies.
  - Function passes are not allowed to introduce arbitrary new call/ref edges; assertions enforce this model.
  - SCC merge/split ordering is subtle; worklist reinsertion is necessary to avoid stale postorder assumptions.
- Study notes: two key flows to understand are `ModuleToPostOrderCGSCCPassAdaptor::run()` for traversal and `updateCGAndAnalysisManagerForPass()` for graph mutation bookkeeping.

## `sources/llvm-project/llvm/lib/Analysis/CMakeLists.txt`
- Purpose: builds the `LLVMAnalysis` component library and configures special compile/link behavior for ML support and floating-point-sensitive constant folding.
- Important symbols/config:
  - Optional TensorFlow/TFLite setup via `LLVM_HAVE_TF_AOT` / `LLVM_HAVE_TFLITE`.
  - `LLVM_INLINER_MODEL_PATH_DEFAULT`, `LLVM_INLINER_MODEL_CURRENT_URL`, `tf_find_and_compile(...)`, `${GeneratedMLSources}`, `${MLDeps}`, `${MLLinkDeps}`.
  - Per-source compile flags for `ConstantFolding.cpp`:
    - MSVC: `/fp:except`
    - GNU/Clang: `-ftrapping-math`
    - both disable PCH for that file.
  - `add_llvm_component_library(LLVMAnalysis ...)` explicitly lists all implementation units, including the files in this group.
  - `check_cxx_symbol_exists(logf128 math.h HAS_LOGF128)` then `target_compile_definitions(... HAS_LOGF128)`.
- Dependencies: CMake helpers for LLVM component libraries, optional TensorFlow tooling, math library symbol probing.
- Integration role: determines which analysis sources are compiled, how ML-generated sources are incorporated, and where special FP semantics are required.
- Risks:
  - Constant folding correctness depends on host FP exception behavior and these compile flags.
  - ML model build/link behavior is configuration-sensitive and partly cache-driven.
- Study notes: this file is the authoritative manifest for the `LLVMAnalysis` library contents in this subset.

## `sources/llvm-project/llvm/lib/Analysis/CallGraph.cpp`
- Purpose: builds and prints the legacy module call graph, including synthetic external caller/callee nodes and callback references.
- Important symbols/config:
  - `CallGraph::CallGraph(Module&)` initializes `ExternalCallingNode` and `CallsExternalNode`, then adds each function.
  - `addToCallGraph`, `populateCallGraphNode`: populate direct calls, indirect/external calls, and callback edges via `forEachCallbackFunction`.
  - `getOrInsertFunction`, `removeFunctionFromModule`, `invalidate`.
  - `CallGraphNode::{print, removeOneAbstractEdgeTo, replaceCallEdge}` manage node-edge mutation.
  - New PM pieces: `CallGraphAnalysis`, `CallGraphPrinterPass`, `CallGraphSCCsPrinterPass`.
  - Legacy pass: `CallGraphWrapperPass`.
- Dependencies: IR call/callback inspection, SCC iteration for printing, pass manager glue.
- Integration role: legacy call-graph analysis structure used by older passes and printers; distinct from `LazyCallGraph` used by the modern CGSCC manager.
- Risks:
  - Indirect calls conservatively target the external callee node.
  - Address-taken functions are assumed callable from outside unless filtered by callback rules.
  - `replaceCallEdge` does linear scans and has careful callback-edge maintenance; mutation-heavy clients must update consistently.
- Study notes: the synthetic nodes are central: one models unknown external callers into local functions, the other models local functions calling unknown external code.

## `sources/llvm-project/llvm/lib/Analysis/CallGraphSCCPass.cpp`
- Purpose: legacy call-graph-SCC pass manager and pass base class for bottom-up SCC traversal over `CallGraph`.
- Important symbols/config:
  - CLI/config: `MaxDevirtIterations` and `MaxSCCIterations` statistic.
  - `CGPassManager`: legacy `ModulePass` + `PMDataManager` that runs `CallGraphSCCPass`es and nested `FPPassManager`s.
  - Core methods: `RunPassOnSCC`, `RefreshCallGraph`, `RunAllPassesOnSCC`, `runOnModule`.
  - `CallGraphSCC::{ReplaceNode, DeleteNode}` keep SCC iterator state coherent during graph mutation.
  - `CallGraphSCCPass::assignPassManager` and `getAnalysisUsage`.
  - `PrintCallGraphPass` and `DummyCGSCCPass`.
- Dependencies: legacy pass manager infrastructure, `CallGraph`, `AbstractCallSite`, timing/remarks/debug support.
- Integration role: older CGSCC execution model; refreshes the legacy call graph after function passes and supports repeated SCC processing when indirect calls become direct.
- Risks:
  - `RefreshCallGraph` is heuristic for detecting devirtualization after arbitrary function passes.
  - Mixed execution of function passes and SCC passes can leave the call graph stale until refresh.
  - Legacy infrastructure has more manual invalidation/update burden than the newer `LazyCallGraph` path.
- Study notes: compare this file with `CGSCCPassManager.cpp` to see the transition from legacy manual refresh to new incremental graph-update infrastructure.

## `sources/llvm-project/llvm/lib/Analysis/CallPrinter.cpp`
- Purpose: DOT/viewer support for module call graphs, optionally annotated with relative “heat” and call-count edge labels.
- Important symbols/config:
  - CLI flags: `callgraph-heat-colors`, `callgraph-show-weights`, `callgraph-multigraph`, `callgraph-dot-filename-prefix`.
  - `CallGraphDOTInfo`: wraps `Module`, `CallGraph`, per-function aggregated caller frequency map, and optional BFI lookup.
  - `removeParallelEdges()` collapses duplicate edges unless multigraph mode is enabled.
  - `GraphTraits<CallGraphDOTInfo *>` starts at the external-caller node.
  - `DOTGraphTraits<CallGraphDOTInfo *>` provides labels, hidden-node logic, edge weight labels, and heat-color attributes.
  - Entrypoints: `doCallGraphDOTPrinting`, `viewCallGraph`, new PM passes `CallGraphDOTPrinterPass` / `CallGraphViewerPass`, legacy passes `CallGraphDOTPrinter` / `CallGraphViewer`.
- Dependencies: `CallGraph`, `BlockFrequencyInfo`, heat-color utilities, DOT graph writer, module/function analysis manager proxy.
- Integration role: visualization/debugging for call graph structure, with optional BFI-informed styling.
- Risks:
  - “Frequency” is static and derived from number of call sites/callers here, not real profile counts.
  - Parallel-edge removal mutates the temporary `CallGraph` used for display.
- Study notes: `LookupBFI` is plumbed through, but the visible heat computation here is based on aggregated call counts, not direct use of BFI per node.

## `sources/llvm-project/llvm/lib/Analysis/CaptureTracking.cpp`
- Purpose: determines whether pointer values are captured, optionally before a given instruction or with earliest-capture location tracking.
- Important symbols/config:
  - CLI/config: `capture-tracking-max-uses-to-explore`, stats `NumCaptured*`.
  - `CaptureTracker` base plus internal trackers:
    - `SimpleCaptureTracker`
    - `CapturesBefore`
    - `EarliestCaptures`
  - Public APIs:
    - `PointerMayBeCaptured(...)`
    - `PointerMayBeCapturedBefore(...)`
    - `FindEarliestCapture(...)`
    - `DetermineUseCaptureKind(...)`
  - Uses `CaptureComponents`/`CaptureResult`/`UseCaptureInfo` to distinguish address/provenance/return capture cases.
- Dependencies: `AliasAnalysis` capture metadata on calls, CFG reachability (`isPotentiallyReachable`), `DominatorTree`, `LoopInfo`, `ValueTracking`, pointer-related IR instructions/intrinsics.
- Integration role: shared utility for alias analysis and other optimizations that need escape reasoning.
- Risks:
  - Bails out conservatively on too many uses.
  - Non-instruction uses default to full capture.
  - Some instructions are treated specially with nuanced component-level capture semantics; clients must understand `WithoutRet` vs `WithRet`.
  - `CapturesBefore` relies on reachability pruning and same-function reasoning.
- Study notes: `DetermineUseCaptureKind()` is the semantic core; the rest of the file is graph traversal and stopping policy.

## `sources/llvm-project/llvm/lib/Analysis/CmpInstAnalysis.cpp`
- Purpose: helper routines for folding/analyzing compare instructions, especially mapping predicates to compact codes and decomposing compares into masked bit tests.
- Important symbols/config:
  - `getICmpCode`, `getPredForICmpCode`, `predicatesFoldable`.
  - `getPredForFCmpCode`.
  - `decomposeBitTestICmp` and `decomposeBitTest`: convert compares such as `<`, `==`, `!=`, truncation-based tests, and masked-and patterns into `DecomposedBitTest {X, Mask, C, Pred}`.
- Dependencies: IR compare instructions, constants/APInt, `PatternMatch`.
- Integration role: utility layer likely used by folds/transforms that reason about compares in canonical bit-test form.
- Risks:
  - Decomposition is intentionally pattern-limited; many cases return `std::nullopt`.
  - Signed/unsigned and strict/non-strict predicate normalization is subtle.
  - Pointer compares are excluded in `decomposeBitTest`.
- Study notes: the useful mental model is “recognize compare-as-mask-test”; the code first canonicalizes predicates, then matches powers-of-two / negated-powers-of-two / `and` / `trunc` forms.

## `sources/llvm-project/llvm/lib/Analysis/CodeMetrics.cpp`
- Purpose: computes structural/code-size metrics for blocks/functions/loops, including instruction counts, call counts, vector usage, convergence properties, and non-duplicatability.
- Important symbols/config:
  - Ephemeral-value discovery helpers:
    - `appendSpeculatableOperands`
    - `completeEphemeralValues`
    - `CodeMetrics::collectEphemeralValues` for loop/function scopes
  - `extendsConvergenceOutsideLoop`
  - `CodeMetrics::analyzeBasicBlock`
  - Metrics updated include `NumInsts`, `NumCalls`, `NumInlineCandidates`, `NumVectorInsts`, `NumRets`, `NumBBInsts`, `usesDynamicAlloca`, `isRecursive`, `notDuplicatable`, `Convergence`.
- Dependencies: `AssumptionCache`, `LoopInfo`, `TargetTransformInfo`, convergence-control IR, instruction cost model.
- Integration role: reusable cost/shape summary for inlining and other profitability heuristics.
- Risks:
  - Ephemeral-value pruning depends on `llvm.assume` chains and only speculates through side-effect-free non-terminators.
  - Instruction counts are target-dependent via `TTI.getInstructionCost`.
  - `notDuplicatable` is conservative around tokens, convergent calls, indirect branches, and `cannotDuplicate` calls.
- Study notes: analyze in two phases: first identify ephemeral values to ignore, then walk instructions and accumulate metrics with special cases for calls, allocas, vectors, tokens, and convergence.
