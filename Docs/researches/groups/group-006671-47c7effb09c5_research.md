## `sources/llvm-project/llvm/lib/Transforms/Scalar/ConstraintElimination.cpp`
Purpose: function-local scalar pass that proves comparisons or comparison-like intrinsics redundant from dominating facts, then replaces them with constants or simpler ops. It builds an explicit linear constraint system rather than relying on `LazyValueInfo`.

Important symbols/configuration:
- `MaxRows`, `DumpReproducers`, `EliminatedCounter`, `NumCondsRemoved` control solver size, optional repro IR emission, debug gating, and stats.
- `ConditionTy`, `FactOrCheck`, `State`, `StackEntry`, `ConstraintTy`, `ConstraintInfo` are the core data model.
- `ConstraintInfo` owns separate signed/unsigned `ConstraintSystem`s plus value-index maps and cross-system fact transfer.
- `decompose()` and `decomposeGEP()` normalize IR into affine-ish forms with preconditions; supported patterns include no-wrap add/sub/mul/shl, casts, disjoint-or, some GEP offsets, and selected trunc/extend forms.
- `State::addInfoFor()` and `addInfoForInductions()` harvest facts/checks from branches, switches, assumes, min/max, saturating intrinsics, `abs`, overflow intrinsics, `udiv/urem`, non-volatile memory accesses, and some loop induction/header patterns.

Dependencies:
- Heavy use of LLVM analyses: `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `ValueTracking`, `MemoryBuiltins`.
- Uses `ConstraintSystem` as the solver backend and `PatternMatch` extensively for IR recognition.
- Reproducer generation depends on cloning/remapping utilities and verifier support.

Integration role:
- `eliminateConstraints()` collects facts/checks, sorts them by dominator DFS order, incrementally pushes/pops constraints with lexical dominance scope, then simplifies `icmp`, `llvm.[su]cmp`, `llvm.[su]{min,max}`, and `ssub_with_overflow`.
- The pass preserves domtree, loop info, scalar evolution, and CFG analyses on change.
- Optional reproducer emission packages successful proofs into synthetic functions under an optimization remark.

Risks:
- Soundness depends on strict gating through no-wrap flags, non-negativity preconditions, dominance ranges, and supported-width checks; mistakes here would miscompile.
- The solver is bounded by `MaxRows`; missed optimizations are expected when systems grow.
- Signed/unsigned transfer logic is order-sensitive, explicitly noted by a FIXME.
- GEP reasoning is intentionally narrow: limited nested-GEP support, single variable-offset cases, and <=64-bit index arithmetic.

Study notes:
- Read `getConstraint()` and `decompose()` first; they define the proof vocabulary.
- Then follow `State::addInfoFor()` to see where facts originate.
- Finally trace `eliminateConstraints()` for the dominance-stack algorithm and `checkAndReplaceCondition()` for the actual rewrite boundary.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/CorrelatedValuePropagation.cpp`
Purpose: classic CVP pass that uses `LazyValueInfo` and constant-range reasoning to propagate edge/CFG-derived facts into local IR simplifications, predicate rewrites, dead switch cases, and attribute/no-wrap deductions.

Important symbols/configuration:
- Many `STATISTIC`s track simplification classes: phis/selects/cmps, division narrowing, signed-to-unsigned rewrites, no-wrap deductions, intrinsic simplifications, range/nonnull inference.
- `getConstantAt()` and `getValueOnEdge()` are key LVI helpers for block/edge-specific value resolution.
- Main transforms are split into targeted helpers: `processSelect`, `processPHI`, `processCmp`, `processSwitch`, `processAbsIntrinsic`, `processCmpIntrinsic`, `processMinMaxIntrinsic`, `processOverflowIntrinsic`, `processSaturatingInst`, `processSDivOrSRem`, `processUDivOrURem`, `processAShr`, `processSExt`, `processSIToFP`, `processBinOp`, `processAnd`, `processTrunc`.
- `runImpl()` does a preorder DFS over reachable blocks, then opportunistically infers a function return range attribute.

Dependencies:
- Primary analysis is `LazyValueInfo`; also relies on `DominatorTree`, `InstructionSimplify`, `ValueTracking`, `DomTreeUpdater`, `ConstantRange`, and local CFG simplifiers.
- Uses `IRBuilder` for replacement construction and `SwitchInstProfUpdateWrapper` plus domtree updates when mutating switches.

Integration role:
- This pass is a bridge between path-sensitive analysis and scalar canonicalization: it rewrites instructions in place, folds terminators, marks argument/return attributes, and deduces nowrap/nonneg metadata that later passes can exploit.
- Notable interactions include replacing signed ops with unsigned when ranges prove non-negativity, reducing divide widths, and converting overflow/saturating intrinsics to ordinary arithmetic when safe.
- It preserves domtree and nominally preserves LVI, then deliberately `abandon`s `LazyValueAnalysis` to avoid downstream memory/invalidation cost.

Risks:
- Many rewrites rely on poison/undef discipline; code contains explicit guards such as `isGuaranteedNotToBePoison`, `freeze`, and selective `UndefAllowed` usage.
- Division narrowing/expansion logic is subtle around signed min/-1 UB and around range-based single-iteration `urem` expansion.
- Switch simplification mutates CFG and PHIs; domtree maintenance correctness matters.
- Some transformations optimize for canonicality and later passes, but may increase IR size transiently, especially expanded `udiv/urem`.

Study notes:
- The file is best read as a catalog of LVI-powered local rewrites rather than one algorithm.
- Start with `runImpl()` to see dispatch, then inspect the arithmetic family (`processSDivOrSRem`, `processUDivOrURem`, `processBinOp`) and the intrinsic family (`processCallSite` subtree).
- Compare this pass with `ConstraintElimination`: CVP is range/LVI-driven and broader in rewrite types, while ConstraintElimination is dominator-constraint driven and more proof-centric.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DCE.cpp`
Purpose: straightforward dead code elimination for trivially dead instructions, plus a separate pass for redundant debug-instruction cleanup.

Important symbols/configuration:
- `DCEEliminated` and `DCECounter` provide stats and debug-controlled deletion.
- `DCEInstruction()` is the core primitive: if `isInstructionTriviallyDead()` succeeds, it salvages debug info/knowledge, nulls operands, queues newly-dead operand instructions, and erases the instruction.
- `eliminateDeadCode()` seeds the process by scanning the function once, then drains a `SmallSetVector` worklist for transitive cleanup.
- `RedundantDbgInstEliminationPass::run()` just calls `RemoveRedundantDbgInstrs` per block.

Dependencies:
- Uses `TargetLibraryInfo` in deadness queries.
- Relies on `salvageDebugInfo`, `salvageKnowledge`, `isInstructionTriviallyDead`, and debug-assume utilities from LLVM transforms support.

Integration role:
- `DCEPass` under the new PM preserves CFG analyses only; the legacy `DCELegacyPass` mirrors behavior for old PM.
- This pass is intentionally conservative and local: no CFG rewrites, no speculative analysis, just iterative removal of instructions whose side effects are provably absent.

Risks:
- Effectiveness depends on `isInstructionTriviallyDead`; anything not classified there survives.
- Operand nulling before erase is important for cascading deadness discovery and can be easy to overlook when studying behavior.
- Knowledge/debug salvage must stay aligned with LLVM’s poison/debug semantics to avoid dropping useful metadata.

Study notes:
- This file is small; the key detail is the transitive worklist triggered by operand cleanup, which distinguishes DCE from a one-shot dead-inst sweep.
- If comparing passes, this is the simplest scalar cleanup in the set and often runs after stronger simplifiers expose dead instructions.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DFAJumpThreading.cpp`
Purpose: loop-local jump-threading pass for predictable DFA-style `switch` state machines. It clones blocks along enumerated state-transition paths so cloned switch blocks can branch directly to the next case.

Important symbols/configuration:
- Hidden knobs: `EarlyExitHeuristic`, `MaxPathLength`, `MaxNumVisitiedPaths`, `MaxNumPaths`, `CostThreshold`, `MaxClonedRate`, `MaxOuterUseBlocks`, and `ClViewCfgBefore`.
- `SelectInstToUnfold` and `DFAJumpThreading::unfold()` convert eligible single-use selects into CFG before threading; this broadens candidate recognition.
- `MainSwitch` performs use-def traversal from switch condition PHIs/selects/constants to decide predictability and collect unfoldable selects.
- `AllSwitchPaths` builds `ThreadingPath`s by walking PHI-defined state transitions and CFG paths within the outer loop, then unifies equivalent exit states by switch destination.
- `TransformDFA` does legality/profitability checks with `CodeMetrics`, clones/reuses blocks keyed by `(BB, state)`, updates predecessor/successor PHIs, restores SSA with `SSAUpdaterBulk`, and rewrites cloned switch terminators to unconditional branches.

Dependencies:
- Requires `AssumptionCache`, `DomTreeUpdater`, `LoopInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, cloning/value-mapping helpers, and `CodeMetrics`.
- Uses domtree updates throughout and optionally verifies the function under `EXPENSIVE_CHECKS`.

Integration role:
- Operates on one switch opportunity per function currently, because CFG/LoopInfo interaction is still conservative.
- Integrates with new PM via `DFAJumpThreadingPass::run`; preserves domtree and preserves loop analysis only if not broken.
- Emits optimization remarks for missed profitability/legality cases and successful threading.

Risks:
- Path enumeration can explode; the pass mitigates with multiple hard limits and an early-exit heuristic for same-loop unpredictable inputs.
- Correctness depends on PHI repair, SSA restoration, and clone reuse by state; subtle bugs here can create malformed CFG/SSA.
- Profitability is heuristic and code-size sensitive; cloned-rate and outer-use-block caps try to avoid downstream compile-time/perf regressions.
- Candidate detection is intentionally narrow: switch condition must trace back through PHIs/selects/constants in-loop, and select unfolding has structural constraints.

Study notes:
- Read in order: `MainSwitch::isCandidate()`, `AllSwitchPaths::findTPaths()/unifyTPaths()`, then `TransformDFA`.
- The most important design idea is the state-specific clone cache (`DuplicateBlockMap`): same original block may be reused for multiple threaded paths if the exit state matches.
- This pass is more CFG-structural than the other files here; understanding its PHI and domtree maintenance is more important than individual IR pattern matching.
