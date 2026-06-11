## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeExtractor.cpp`
- Purpose: implements region outlining from a set of basic blocks into a new internal function, replacing the original region with a call/switch-based control-flow stub and preserving SSA/debug/profile state as much as possible.
- Important symbols: `CodeExtractor`, `CodeExtractorAnalysisCache`, `buildExtractionBlockSet`, `isBlockValidForExtraction`, `findAllocas`, `findInputsOutputs`, `constructFunctionDeclaration`, `emitFunctionBody`, `emitReplacerCall`, `insertReplacerCall`, `fixupDebugInfoPostExtraction`. The hidden CLI knob `aggregate-extracted-args` forces live-ins/live-outs into a struct parameter.
- Key configuration/behavior: extraction legality rejects block addresses, `musttail`, `eh_typeid_for`, unsupported varargs/lifetime/alloca cases, and malformed EH subgraphs. Return shape is synthesized by `getSwitchType()` and `ExtractedFuncRetVals`: `void`/`i1`/`i16` depending on exit count, or direct return of one output when `FuncRetVal` is used.
- Dependencies: deeply tied to LLVM IR analyses and mutation utilities: `DominatorTree`, `BlockFrequencyInfo`, `BranchProbabilityInfo`, `AssumptionCache`, lifetime intrinsics, EH pads, `SplitBlock`, debug metadata cloning/remapping, and module `DataLayout`/target triple.
- Integration role: this is the core utility behind passes that outline loops/regions/hot-cold splits/parallel regions. It also preserves profile counts/edge weights and reconstructs caller-side loads/stores/lifetime markers so later optimizers still see valid IR.
- Risks: very high semantic surface area. Subtle failure modes include EH CFG legality, varargs handling, shrink-wrapped allocas/lifetime markers, address-space-cast alignment assumptions, PHI splitting at entry/exit, stale assumption cache, and debug metadata remapping when values move across functions.
- Study notes: trace `extractCodeRegion()` end-to-end; it is the orchestration path. The core mental model is: normalize CFG -> compute live-ins/live-outs and movable allocas -> build new callee signature/body -> emit caller stub -> patch PHIs/debug/profile metadata.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeLayout.cpp`
- Purpose: implements two layout heuristics for ordering CFG/call-graph nodes: ExtTSP for basic blocks and CDSort for function clustering, both aiming to improve cache locality.
- Important symbols: `NodeT`, `JumpT`, `ChainT`, `ChainEdge`, `MergeGainT`, `mergeNodes`, `ExtTSPImpl`, `CDSortImpl`, public entry points `computeExtTspLayout`, `calcExtTspScore`, `computeCacheDirectedLayout`.
- Key configuration: many hidden `cl::opt`s tune weights/distances/chain sizes, including `enable-ext-tsp-block-placement`, `ext-tsp-*`, `cdsort-*`, `MaxChainSize`, `ChainSplitThreshold`, `MaxMergeDensityRatio`. ExtTSP distinguishes forward/backward/fallthrough and conditional/unconditional jumps.
- Dependencies: uses only lightweight support/ADT headers plus `CodeLayout.h`; it is algorithmic and largely independent of IR mutation. Inputs are arrays of node sizes/counts and edge counts/offsets.
- Integration role: reusable utility for higher-level block placement and function reordering passes. It converts profile-derived graph data into a new order while preserving entry node position for ExtTSP.
- Risks: heuristic quality depends heavily on profile accuracy and tuning constants. Caching of merge gains and chain-edge mutation must stay coherent; otherwise ordering quality or determinism can regress. Entry preservation and chain size limits are explicit invariants.
- Study notes: follow `run()` in each implementation. For ExtTSP, understand three passes: forced-pair merge, profitable hot-chain merging, then cold-chain cleanup. For CDSort, focus on the priority-queue merge loop and the combined frequency/distance gain formula.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeMoverUtils.cpp`
- Purpose: provides legality checks and helpers for moving instructions or whole basic-block contents within a function without breaking dominance, post-dominance, or memory-dependence constraints.
- Important symbols: `isSafeToMoveBefore(Instruction, ...)`, `isSafeToMoveBefore(BasicBlock, ...)`, `moveInstructionsToTheBeginning`, `moveInstructionsToTheEnd`, `nonStrictlyPostDominate`, `isReachedBefore`. Statistics track rejected moves: dependences, exceptions, PHIs, terminators.
- Dependencies: requires `DominatorTree`, `PostDominatorTree`, `DependenceInfo`, `ScalarEvolution`, and `ValueTracking` speculative-execution checks. If `PDT` or `DI` is missing, motion is rejected.
- Integration role: utility layer for transforms that want conservative block-local or cross-block code motion without re-deriving full legality logic.
- Risks: intentionally conservative. It rejects PHIs/terminators and can block valid moves if analyses are absent. Safety depends on `DependenceInfo` precision and on correct reachability reasoning via dominance plus post-dominance.
- Study notes: the main algorithm computes instructions between source and destination, then checks use/operand dominance, exception/synchronization barriers, and memory dependences. `CheckForEntireBlock` relaxes some same-block use/def constraints for bulk block motion.

## `sources/llvm-project/llvm/lib/Transforms/Utils/ControlFlowUtils.cpp`
- Purpose: builds a “control-flow hub” that redirects multiple incoming branches through synthesized guard blocks, then repairs PHIs and dominator information.
- Important symbols: `ControlFlowHub::finalize`, `redirectToHub`, `convertToGuardPredicates`, `calcPredicateUsingBooleans`, `calcPredicateUsingInteger`, `setupBranchForGuard`, `reconnectPhis`. Branch descriptors are `(BB, Succ0, Succ1)`.
- Key configuration: `MaxControlFlowBooleans` switches encoding strategy. Small outgoing sets use multiple boolean predicates; larger sets collapse target selection to an integer PHI plus compares.
- Dependencies: manipulates IR branches/PHIs directly and optionally updates dominance through `DomTreeUpdater`. Uses `invertCondition` from `Local.h` and `SetVector` for deterministic outgoing ordering.
- Integration role: shared CFG restructuring primitive for transforms that need to funnel many predecessor edges through a structured dispatch sequence while keeping SSA valid.
- Risks: PHI repair is delicate, especially duplicated edges (`Succ0 == Succ1`) and self-loop cases where the moved PHI may reference itself. Guard predicates are ordered, not orthogonal, so outgoing order is semantically significant.
- Study notes: the hub creates `N-1` guard blocks for `N` outgoing targets. The last target is implicit-true. Read `finalize()` first; it shows the whole mutation sequence: collect outgoing blocks, build guards, reconnect PHIs, apply DT updates, then delete dead temporary conditions.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CountVisits.cpp`
- Purpose: a tiny pass used to count how many times each function has been visited.
- Important symbols: `CountVisitsPass::run`, global `STATISTIC(MaxVisited)`, and `Counts[F.getName()]`.
- Dependencies: uses the new pass manager `FunctionAnalysisManager` API and LLVM `STATISTIC`.
- Integration role: diagnostic/testing infrastructure rather than an optimization utility; it preserves all analyses and mutates only internal pass state.
- Risks: keyed by function name, so same-named functions across modules or IR units would alias if reused beyond intended scope.
- Study notes: useful mostly as pass-manager instrumentation reference; the implementation is intentionally minimal.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CtorUtils.cpp`
- Purpose: utilities for reading and pruning `llvm.global_ctors`.
- Important symbols: `optimizeGlobalCtorsList`, `findGlobalCtors`, `parseGlobalCtors`, `removeGlobalCtors`.
- Key behavior: only handles a narrow, safe shape of `llvm.global_ctors`: unique initializer, array form, function pointer entries with zero-arg functions or nulls. Entries are examined in stable priority order before removal.
- Dependencies: works at `Module`/`GlobalVariable`/`ConstantArray` level only; no analyses required.
- Integration role: helper for passes that can fold/remove global constructors after proving a constructor is unnecessary or evaluable.
- Risks: deliberately bails on complex ctor shapes, non-unique initializers, or non-zero-arg functions. Removal may replace the entire global variable if array size changes, so users must tolerate GV replacement.
- Study notes: the callback contract in `optimizeGlobalCtorsList` is the extension point; everything else is validation/parsing/rebuild logic.

## `sources/llvm-project/llvm/lib/Transforms/Utils/DXILUpgrade.cpp`
- Purpose: upgrades/drops DXIL-specific metadata that LLVM does not want to preserve as first-class internal state.
- Important symbols: `handleValVerMetadata`, `DXILUpgradePass::run`.
- Key behavior: currently only handles named metadata `dx.valver`, logs validation version under `LLVM_DEBUG`, then drops and erases the metadata node.
- Dependencies: module pass infrastructure plus `FunctionAnalysisManagerModuleProxy` preservation because functions are not changed.
- Integration role: preprocessing/normalization step for DXIL-imported modules before downstream generic LLVM passes run.
- Risks: scope is intentionally narrow; future DXIL metadata kinds would need separate handling. This pass assumes validation version is semantically discardable for later LLVM processing.
- Study notes: a good example of a metadata-only module transform that returns selective preserved analyses rather than `all()` when it mutates the module.

## `sources/llvm-project/llvm/lib/Transforms/Utils/DebugSSAUpdater.cpp`
- Purpose: SSA reconstruction utility specialized for debug value locations rather than IR `Value`s, plus helpers for building variable live-range tables.
- Important symbols: `DbgValueDef`, `DbgSSAPhi`, `DebugSSAUpdater`, `SSAUpdaterTraits<DebugSSAUpdater>`, `DbgValueRangeTable::addVariable`, `SSAValueNameMap::addValue`.
- Dependencies: uses CFG traversal, debug record APIs, `SSAUpdaterImpl`, and scope/inlining metadata (`DIScope`, `DILocation`, `DILocalVariable`). Debug SSA blocks/phis are abstract wrappers, not real IR PHIs.
- Integration role: supports debug info salvage and range reconstruction when transforms rewrite SSA and need updated variable-location coverage.
- Risks: notable limitation comments remain: no `#dbg_assign` support in range discovery, fragment handling for declare-style variables is incomplete, and PHI-like debug merging can become subtle in loops/self-referential cases.
- Study notes: `DebugSSAUpdater` only solves availability of debug locations; `DbgValueRangeTable::addVariable` is the higher-level consumer that scans a function, seeds per-block values, queries live-ins, and emits instruction-range-to-location mappings.

## `sources/llvm-project/llvm/lib/Transforms/Utils/Debugify.cpp`
- Purpose: injects synthetic debug info (`-debugify`) or records/checks original debug info preservation, with support for legacy PM, new PM, and pass instrumentation.
- Important symbols: `applyDebugifyMetadata`, `collectDebugInfoMetadata`, `checkDebugInfoMetadata`, `stripDebugifyMetadata`, `NewPMDebugifyPass`, `NewPMCheckDebugifyPass`, `DebugifyEachInstrumentation`, legacy `Debugify*Pass`/`CheckDebugify*Pass`.
- Key configuration: CLI flags `debugify-atoms`, `debugify-quiet`, `debugify-func-limit`, `debugify-level`. Compile-time feature gates affect origin tracking / coverage behavior. Synthetic mode stamps lines and variables; original mode snapshots/restores metadata accounting.
- Dependencies: very broad debug stack usage: `DIBuilder`, `DILocation`, debug records, JSON reporting, pass instrumentation hooks, module flags, and optional symbolization of tracked debug-origin stacks.
- Integration role: essential testing/validation infrastructure for optimizer debug-info preservation, both standalone and wrapped around every pass.
- Risks: this file mixes multiple modes and PMs, so control flow is dense. Synthetic debug info intentionally fabricates metadata; misuse outside testing would be wrong. Original-debug verification is approximate in places and skips some categories (for example complex expressions/fragments are only partially diagnosed).
- Study notes: separate the two use cases mentally. Synthetic mode = generate/check/strip against `llvm.debugify`. Original mode = snapshot before a pass, compare after, optionally emit JSON bug reports. The file also contains helpful utilities like `findTerminatingInstruction()` for musttail/deopt-aware placement.

## `sources/llvm-project/llvm/lib/Transforms/Utils/DeclareRuntimeLibcalls.cpp`
- Purpose: declares all target-available runtime libcalls in a module using `RuntimeLibraryAnalysis`.
- Important symbols: `DeclareRuntimeLibcallsPass::run`, `mergeAttributes`.
- Key behavior: iterates `RTLIB::libcall_impls()`, checks availability, queries type/attributes/calling convention, creates declarations with `getOrInsertFunction`, and merges inferred attrs into existing declarations when types match. Fallback type is `void (...)` if the target info lacks a precise type.
- Dependencies: relies on `RuntimeLibcallInfo`, `RuntimeLibraryAnalysis`, `DataLayout`, and `Triple`.
- Integration role: establishes canonical runtime callee declarations for later lowering/expansion passes and target-specific codegen paths.
- Risks: note the `TODO`: if the existing declaration type differs, the pass does not fix it beyond insertion; mismatched preexisting prototypes can limit attribute/calling-convention refinement.
- Study notes: `mergeAttributes` is additive across function, return, and parameter attrs; it preserves existing attrs while merging target-provided ones.

## `sources/llvm-project/llvm/lib/Transforms/Utils/DemoteRegToStack.cpp`
- Purpose: converts SSA values back to memory by spilling an instruction result or PHI result to an `alloca`, enabling later CFG surgery without SSA constraints.
- Important symbols: `DemoteRegToStack`, `DemotePHIToStack`.
- Key behavior: allocates an entry-block (or caller-specified) stack slot, inserts loads before each use, inserts stores after the defining instruction or along predecessor edges, and splits critical edges for `invoke`/`callbr` so stores have legal insertion points.
- Dependencies: IR CFG helpers such as `SplitCriticalEdge`, `isCriticalEdge`, `GetSuccessorNumber`, and EH-aware placement around `invoke`, `callbr`, `catchswitch`.
- Integration role: classic utility used by reg2mem-style simplification and transforms that temporarily abandon SSA to ease restructuring.
- Risks: this is semantically intrusive and pessimal for optimization. EH/terminator cases are tricky, and volatile reload choice is caller-controlled only for `DemoteRegToStack`. The code assumes certain unsupported cases are unreachable or pre-split.
- Study notes: compare instruction demotion vs PHI demotion: instruction demotion rewrites uses first, then stores the produced value; PHI demotion stores on each incoming edge and replaces the PHI with reloads.

## `sources/llvm-project/llvm/lib/Transforms/Utils/EntryExitInstrumenter.cpp`
- Purpose: inserts function-entry and function-exit instrumentation calls based on function attributes, including platform-specific handling for `mcount`-style hooks.
- Important symbols: `insertCall`, `runOnFunction`, `EntryExitInstrumenterPass`, `PostInlineEntryExitInstrumenter`.
- Key configuration: reads attributes `instrument-function-entry`, `instrument-function-exit`, and post-inline variants. Known targets/functions get custom calling conventions/arguments, e.g. `returnaddress` for RISC-V/AArch64/LoongArch and deferred handling for SystemZ.
- Dependencies: IR intrinsics (`returnaddress`), debug info for call locations, target triple queries, legacy/new PM pass plumbing.
- Integration role: shared utility pass for frontend/backend instrumentation schemes such as profiling hooks and `__cyg_profile_func_*`.
- Risks: only a fixed whitelist of instrumentation function names is supported; anything else is fatal. Musttail returns require special placement, naked and `available_externally` functions are skipped, and target-specific ABI assumptions are embedded here.
- Study notes: the implementation “consumes” the function attributes after insertion to avoid duplicate instrumentation if the pass runs again.

## `sources/llvm-project/llvm/lib/Transforms/Utils/EscapeEnumerator.cpp`
- Purpose: enumerates all escape points from a function, including normal returns/resumes and, optionally, implicit exceptional exits from throwing calls.
- Important symbols: `EscapeEnumerator::Next`, `getDefaultPersonalityFn`.
- Key behavior: first yields insertion points at existing `return`/`resume`/terminating-musttail-call sites. If exception handling is requested and the function may throw, it synthesizes a cleanup landing pad/resume block and rewrites throwing `call`s into `invoke`s targeting that cleanup.
- Dependencies: EH personality helpers, `changeToInvokeAndSplitBasicBlock`, module target triple, and optional dominator-tree updating via `DTU`.
- Integration role: helper for transforms/instrumentation that need to inject code on every function exit path, including unwinding paths that are not already explicit.
- Risks: scoped EH personalities are rejected with `report_fatal_error`, and musttail calls are excluded from invoke conversion. Rewriting calls into invokes is a substantial CFG mutation with downstream analysis consequences.
- Study notes: `Next()` is stateful: repeated calls walk explicit exits first, then possibly create one shared exceptional exit and return an insertion point there.
