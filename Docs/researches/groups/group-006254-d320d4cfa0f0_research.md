## `sources/llvm-project/llvm/lib/Analysis/IVUsers.cpp`
- Purpose: builds `IVUsers`, a loop analysis that finds “interesting” induction-variable-derived expressions and records unreduced users for later transforms such as LSR.
- Key entry points: `IVUsersAnalysis::run`, legacy `IVUsersWrapperPass`, `IVUsers::IVUsers`, `IVUsers::AddUsersIfInteresting`, `IVUsers::getExpr`, `IVUsers::getStride`, and `IVStrideUse::deleted`.
- Core logic: `isInteresting` only treats certain `SCEVAddRecExpr`/`SCEVAddExpr` shapes as worth tracking; `AddUsersIfInteresting` recursively walks use-def chains, rejects unsafe/speculative or illegal-width expressions, skips ephemeral values, and records terminal users through `AddUser`.
- Post-inc handling: `IVUseShouldUsePostIncValue` decides pre-inc vs post-inc by loop containment, latch dominance, and PHI incoming blocks. `normalizeForPostIncUseIf` is guarded by an invertibility check via `denormalizeForPostIncUse`; non-invertible normalization discards the use.
- Dependencies: `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `CodeMetrics`, `DataLayout`, and SCEV normalization helpers. This is analysis infrastructure for loop-strength-reduction style consumers.
- Risks/study notes: behavior is intentionally conservative around non-affine addrecs, unsafe speculation, >64-bit integers, illegal integer types, and values outside the loop. Read `AddUsersIfInteresting` first; it is the control center for recursion, filtering, and post-inc normalization.

## `sources/llvm-project/llvm/lib/Analysis/ImportedFunctionsInliningStatistics.cpp`
- Purpose: tracks and dumps statistics about inlining involving imported functions, mainly for ThinLTO diagnostics.
- Configuration: hidden CLI flag `-inliner-function-import-stats` with `basic` and `verbose` modes. “Imported” is detected solely from `thinlto_src_module` metadata.
- Main data flow: `createInlineGraphNode` interns per-function nodes by name, `recordInline` updates raw inline counts and a caller→callee graph, `setModuleInfo` counts all defined/imported functions, and `dump` emits summary and optional per-function detail.
- Real-inline computation: `calculateRealInlines` deduplicates `NonImportedCallers` and runs DFS from non-imported roots; `dfs` increments `NumberOfRealInlines` through reachable inlined callees, effectively measuring propagation into the importing module.
- Dependencies/integration: used by inline advisor code as an optional side-channel; relies on `Function`, `Module`, STL formatting, and LLVM sorting utilities.
- Risks/study notes: keys are function names, not stable `Function*`, because functions may disappear; name collisions across contexts are only safe as far as module naming rules permit. `dump` mutates state by calling `calculateRealInlines()` and clearing `NonImportedCallers`, so repeated dumps are not obviously idempotent from this file alone.

## `sources/llvm-project/llvm/lib/Analysis/IndirectCallPromotionAnalysis.cpp`
- Purpose: selects profitable promotion candidates from indirect-call value profile metadata.
- Configuration knobs: `-icp-remaining-percent-threshold`, `-icp-total-percent-threshold`, `-icp-minimum-count-threshold`, `-icp-max-prom`, and `-icp-max-num-vtables`.
- Core heuristic: `isPromotionProfitable` requires candidate count to clear absolute, remaining-count, and total-count thresholds. `getProfitablePromotionCandidates` scans sorted value-profile targets in order and stops at the first unprofitable target.
- Main API: `getPromotionCandidatesForInstruction` fetches `InstrProfValueData` via `getValueProfDataFromInst`, enlarges the requested array size to at least `MaxNumPromotions`, computes `NumCandidates`, and returns the backing `MutableArrayRef`.
- Dependencies/integration: relies on instruction profile metadata (`InstrProf.h`) and is intended as analysis support for ICP transforms, not a transform itself.
- Risks/study notes: profitability depends on target ordering already being by descending count. Early stop means a later candidate is never considered once one fails, so correctness assumes monotonic desirability of sorted counts.

## `sources/llvm-project/llvm/lib/Analysis/InlineAdvisor.cpp`
- Purpose: implements inline-advisor orchestration, including default advisor behavior, mandatory advice, replay wrapping, optional plugin substitution, optional IR2Vec setup, and remark/statistics plumbing.
- Important types/functions: `InlineAdvice`, `DefaultInlineAdvice`, `MandatoryInlineAdvice`, `InlineAdvisor`, `InlineAdvisorAnalysis::Result::tryCreate`, `getDefaultInlineAdvice`, `shouldInline`, `setInlineRemark`, `emitInlinedInto`, and `AnnotateInlinePassName`.
- Decision flow: `getDefaultInlineAdvice` gathers analyses from `FunctionAnalysisManager`, computes `InlineCost` through `getInlineCost`, then calls `shouldInline`. `shouldInline` handles always/never/too-costly cases, optional deferral via `shouldBeDeferred`, emits ORE remarks, and optionally adds an `inline-remark` function attribute to the callsite.
- Advisor lifecycle: `InlineAdvisor` constructor enables `ImportedFunctionsInliningStatistics` when configured; destructor dumps stats. `getAdvice` routes either to mandatory-only decisions (`getMandatoryKind`) or advisor-specific advice generation.
- Dependencies/integration: central glue among `InlineCost`, `OptimizationRemarkEmitter`, `ProfileSummaryAnalysis`, `TargetIRAnalysis`, `AssumptionAnalysis`, `EphemeralValuesAnalysis`, replay advisors, and imported-function stats. It is the top-level policy layer above raw inline-cost analysis.
- Risks/study notes: several behaviors are compile-time gated (`LLVM_HAVE_TFLITE`, TF AOT, plugin registration). `shouldBeDeferred` uses caller-of-caller cost reasoning and can change profitability in nonlocal ways; if studying inline decisions end-to-end, read `shouldInline` and `shouldBeDeferred` alongside `InlineCost.cpp`.

## `sources/llvm-project/llvm/lib/Analysis/InlineCost.cpp`
- Purpose: implements LLVM’s main inline-cost engine plus feature extraction for ML-style advisors, attribute-based hard decisions, viability checks, and `InlineParams` construction.
- Configuration surface is large: thresholds (`inline-threshold`, `inlinehint-threshold`, hot/cold thresholds), penalties (`inline-call-penalty`, `inline-instr-cost`, `inline-memaccess-cost`), stack-size limits, cost-benefit toggles/multipliers, `inline-all-viable-calls`, and debug/annotation controls.
- Core architecture: abstract `CallAnalyzer` walks the callee in callsite context, tracking simplifications, dead blocks, pointer base+offset reasoning, SROA opportunities, load elimination, recursion, stack growth, and uninlinable constructs. `InlineCostCallAnalyzer` adds threshold/cost accounting and cost-benefit analysis. `InlineCostFeaturesAnalyzer` emits feature vectors instead of a final cost.
- Important behavior: argument-to-parameter remapping seeds `SimplifiedValues`; the visitor folds constants, prunes dead CFG via known branch/switch outcomes, discounts callsite setup cost, models vector/single-BB/static bonuses, rejects problematic constructs (`indirectbr`, `returns_twice`, varargs init, `localescape`, recursion, oversized stack/dynamic alloca), and can stop early once cost crosses threshold.
- Public APIs: `getInlineCost`, `getInliningCostEstimate`, `getInliningCostFeatures`, `getAttributeBasedInliningDecision`, `isInlineViable`, `getInlineParams*`, and `getCallsiteCost`. These are the main interfaces consumed by advisors and inline-ordering code.
- Dependencies/integration: extremely coupled to `TTI`, `TLI`, `BFI`, `PSI`, `AssumptionCache`, `EphemeralValuesCache`, constant folding/simplify utilities, loop/dominator analyses, and ORE remarks. It is the canonical inliner heuristic implementation.
- Risks/study notes: many heuristics are layered and stateful, so subtle interactions matter more than any single threshold. The best study path is `getInlineCost` → `InlineCostCallAnalyzer::analyze` → `CallAnalyzer::analyzeBlock`/visitor methods → `finalizeAnalysis`. Watch for conservative bailouts and for thresholds being mutated by caller/callee attributes, hotness, and target hooks.

## `sources/llvm-project/llvm/lib/Analysis/InlineOrder.cpp`
- Purpose: provides heap-based abstractions for choosing which callsite to inline next, with pluggable priority policies.
- Configuration: `-inline-priority-mode` selects `size`, `cost`, `cost-benefit`, or `ml`; `-module-inliner-top-priority-threshold` defines the cutoff for “reduces caller size” in cost-benefit ordering.
- Priority models: `SizePriority` uses callee instruction count; `CostPriority` uses `InlineCost`; `CostBenefitPriority` first prefers caller-size reduction, then callsites carrying cost-benefit data ordered by benefit/cost ratio, then plain lower cost; `MLPriority` currently also falls back to cost.
- Main machinery: `PriorityInlineOrder<PriorityT>` stores a heap of `CallBase*` plus cached priorities. `pop_heap_adjust` lazily recomputes only the popped-front candidate and requeues it if its desirability decreased after prior inlining.
- Dependencies/integration: uses `getInlineCost` via `getInlineCostWrapper` and therefore pulls `FAM` analyses (`PSI`, `ORE`, `AssumptionCache`, `BFI`, `TLI`, `TTI`). `getInlineOrder` optionally defers to a plugin analysis factory.
- Risks/study notes: lazy recomputation only handles priority decreases, not increases, by design. Ordering quality therefore depends on this asymmetry being acceptable for module inlining. For behavior questions, compare `CostBenefitPriority::isMoreDesirable` with the cost model produced in `InlineCost.cpp`.

## `sources/llvm-project/llvm/lib/Analysis/InstCount.cpp`
- Purpose: counts LLVM IR instructions, basic blocks, and non-external functions, with separate statistic buckets for normal and “pre-optimization” runs.
- Main structure: `InstCount` is an `InstVisitor` that increments global `STATISTIC`s for functions, blocks, and every opcode via `Instruction.def` macro expansion.
- Pass entry: `InstCountPass::run` logs under `DEBUG_TYPE "instcount"` and visits a single function, preserving all analyses.
- Important symbols: `TotalInsts`, `TotalBlocks`, `TotalFuncs`, per-opcode `Num<OPCODE>Inst`, and corresponding `*PreOptimization` versions. Largest-function stats use `updateMax`.
- Dependencies/integration: lightweight instrumentation pass built on `InstVisitor`, `Statistic`, and `Function::getInstructionCount`; useful for metrics/telemetry rather than optimization.
- Risks/study notes: unknown instructions are treated as fatal via `visitInstruction` + `llvm_unreachable`, so correctness depends on `Instruction.def` covering all opcodes. Since stats are global, interpretation depends on pass scheduling and whether the pre-optimization mode is used consistently.

## `sources/llvm-project/llvm/lib/Analysis/InstructionPrecedenceTracking.cpp`
- Purpose: caches the first “special” instruction per basic block and answers fast queries about whether a block contains such instructions and whether a given instruction is preceded by one.
- Core API: `getFirstSpecialInstruction`, `hasSpecialInstructions`, `isPreceededBySpecialInstruction`, plus cache maintenance hooks `insertInstructionTo`, `removeInstruction`, `removeUsersOf`, and `clear`.
- Cache model: `FirstSpecialInsts` is populated lazily per block. On mutation, the class mostly invalidates by erasing the block entry rather than incrementally repairing order.
- Debug validation: under `NDEBUG` off, `validate`/`validateAll` check cache correctness; hidden flag `-ipt-expensive-asserts` forces full validation on every query.
- Specializations shown: `ImplicitControlFlowTracking::isSpecialInstruction` marks instructions that may not transfer execution to the successor; `MemoryWriteTracking::isSpecialInstruction` marks memory writers except `experimental_widenable_condition`.
- Dependencies/integration: uses `ValueTracking` for control-flow guarantees and `PatternMatch` for intrinsic filtering. It is a reusable local-ordering helper for analyses/transforms that care about implicit control flow or memory writes.
- Risks/study notes: correctness depends on clients calling invalidation hooks whenever tracked blocks change. The cache only tracks the first special instruction, so any misuse after IR mutation can silently skew dominance/precedence reasoning unless debug validation is enabled.
