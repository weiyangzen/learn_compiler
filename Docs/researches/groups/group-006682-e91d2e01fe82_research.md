## `sources/llvm-project/llvm/lib/Transforms/Scalar/Reassociate.cpp`
- Purpose: implements LLVM’s scalar reassociation pass for associative/commutative expressions, primarily to improve constant folding, CSE/GCSE, LICM, PRE, and loop motion by reordering expression trees into a canonical, profitability-driven shape.

- Important symbols/configuration:
  - `ReassociatePass::BuildRankMap`, `getRank`, `canonicalizeOperands`: establish the ordering heuristic. Constants/globals rank `0`, args rank above that, and instructions are ranked from reverse postorder so loop-local values tend to sink later.
  - `LinearizeExprTree` and `RewriteExprTree`: core destructive normalize/rebuild pair. Trees are flattened into weighted leaves, optimized, then written back into reused or newly created IR nodes.
  - `OptimizeExpression` dispatches to `OptimizeAndOrXor`, `OptimizeXor`, `OptimizeAdd`, `OptimizeMul`.
  - `XorOpnd` plus `CombineXorOpnd` implements bitwise-specific xor simplifications such as combining `x|C` / `x&C` forms.
  - `RemoveFactorFromExpression`, `FindSingleUseMultiplyFactors`, `buildMinimalMultiplyDAG`: factor common multiplicative structure and rebuild cheaper multiply DAGs.
  - `BreakUpSubtract`, `NegateValue`, `LowerNegateToMultiply`, `ConvertShiftToMul`, `convertOrWithNoCommonBitsToAdd`: canonicalization steps that expose more reassociation opportunities.
  - `UseCSELocalOpt` gates a local-CFG restriction on pair-based CSE reordering.
  - Statistics: `NumChanged`, `NumAnnihil`, `NumFactor`.

- Dependencies:
  - Heavy use of `PatternMatch`, `ValueTracking`, `ConstantFolding`, `Local.h`, `APInt/APFloat`, and CFG/postorder utilities.
  - Relies on instruction flags semantics: fast-math flags, `nsw`/`nuw`, poison/undef behavior, and dominance-safe instruction motion.

- Integration role:
  - Runs per function, builds rank and pair maps once, walks RPO-reachable blocks, optimizes instructions, then reprocesses a `RedoInsts` worklist to catch newly exposed opportunities and erase dead IR.
  - Exposes both new PM (`ReassociatePass::run`) and legacy PM (`ReassociateLegacyPass`) entry points.

- Risks:
  - `LinearizeExprTree` is intentionally destructive; correctness depends on always rebuilding or replacing the root afterward.
  - Overflow/fast-math flag preservation is delicate; several paths explicitly recompute or clear flags.
  - There are many unreachable/self-referential-code guards, which suggests malformed or dead IR can easily break naive reasoning.
  - Profitability is heuristic-driven (`PairMap`, local CSE option, multiply DAG thresholding), so compile-time vs. optimization tradeoffs matter.

- Study notes:
  - Read this as a pipeline: canonicalize local forms first, linearize, fold/factor globally, then rewrite.
  - The rank heuristic and `PairMap` heuristic are separate: one mostly shapes motion/locality, the other biases toward exposing reusable subexpressions.
  - The pass mixes algebraic simplification with IR-structure repair; dead instruction cleanup is part of the algorithm, not a post-pass nicety.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Reg2Mem.cpp`
- Purpose: implements the classic “reg2mem” lowering, effectively the inverse of mem2reg. It demotes SSA registers and PHIs into stack slots to make CFG surgery and structurally simple IR easier.

- Important symbols/configuration:
  - `valueEscapes`: marks instructions whose uses cross a basic block boundary or feed a `PHINode`; only sized types are eligible.
  - `runPass`: inserts a sentinel `BitCastInst` named `"reg2mem alloca point"` in the entry block, demotes escaped instructions with `DemoteRegToStack`, then demotes all PHIs with `DemotePHIToStack`.
  - Statistics: `NumRegsDemoted`, `NumPhisDemoted`.

- Dependencies:
  - Requires `SplitAllCriticalEdges` before demotion so PHI lowering has safe edge structure.
  - Uses `DominatorTree` and `LoopInfo` analysis handles only to support critical-edge splitting.
  - Depends on `Transforms/Utils` helpers for the actual demotion logic.

- Integration role:
  - `RegToMemPass::run` is the new PM entry; `RegToMemWrapperPass` is the legacy wrapper.
  - The pass preserves CFG-oriented analyses only after updating critical edges; actual SSA form is intentionally destroyed.

- Risks:
  - It is intentionally broad and lossy: once applied, IR quality drops and optimization opportunities disappear until a later mem2reg/promotion pass.
  - Entry-block structure is assumed to be normal (`pred_empty(entry)`).
  - Existing entry-block allocas are preserved, but all other escaping SSA defs become memory traffic.
  - `runPass` always returns `true`, so this is best treated as a forcing transform, not an opportunistic optimization.

- Study notes:
  - The fake bitcast insertion point is just a stable marker so newly created allocas stay grouped at the top of the entry block.
  - “Escapes” here means “not local to one block / PHI-safe”, not language-level escape analysis.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/RewriteStatepointsForGC.cpp`
- Purpose: rewrites GC-relevant calls/invokes into explicit `gc.statepoint` form and makes relocation of managed pointers explicit with `gc.relocate`/`gc.result`, while repairing IR attributes/metadata that are no longer valid under moving-GC semantics.

- Important symbols/configuration:
  - Top-level control: `RewriteStatepointsForGC::run(Module&, ...)`, `runOnFunction`, `shouldRewriteStatepointsIn`, `findGCStrategy`.
  - Core data structures:
    - `GCPtrLivenessData`: block-local kill/live/live-in/live-out sets.
    - `PartiallyConstructedSafepointRecord`: per-statepoint liveset, emitted token, unwind token, rematerialized values.
    - `DefiningValueMapTy`, `IsKnownBaseMapTy`, `PointerToBaseTy`: caches for base-pointer inference.
    - `BDVState`: lattice state (`Unknown`, `Base`, `Conflict`) for base-defining-value propagation through PHI/select/vector merge shapes.
  - Key phases/functions:
    - `computeLiveInValues`, `findLiveSetAtInst`: sparse-ish block dataflow liveness for GC pointers.
    - `findBaseDefiningValue`, `findBasePointer`, `findBasePointers`: infer actual base pointers from derived pointers, including insertion of synthetic base PHIs/selects/shuffles when needed.
    - `findRematerializationCandidates`, `rematerializeLiveValuesAtUses`, `rematerializeLiveValues`: avoid relocating cheap derived pointers by recomputing them.
    - `makeStatepointExplicitImpl`, `CreateGCRelocates`: emit `gc.statepoint`, `gc.result`, `gc.relocate`.
    - `relocationViaAlloca`: rewrites uses through allocas and then re-promotes with `PromoteMemToReg`.
    - `stripNonValidData`, `stripNonValidAttributesFromPrototype`, `stripNonValidDataFromBody`: remove dereferenceability/noalias/invariant assumptions invalidated by statepoints.
  - Tunables:
    - `spp-print-liveset`, `spp-print-liveset-size`, `spp-print-base-pointers`
    - `spp-rematerialization-threshold`
    - `rs4gc-clobber-non-live`
    - `rs4gc-allow-statepoint-with-no-deopt-info`
    - `rs4gc-remat-derived-at-uses`

- Dependencies:
  - Strong dependence on `DominatorTree`, `TargetTransformInfo`, `TargetLibraryInfo`, `GCStrategy`, `BasicBlockUtils`, `Local.h`, and `PromoteMemToReg`.
  - Uses LLVM GC intrinsics and operand bundles (`deopt`, `gc_transition`) directly.
  - Requires metadata/attribute hygiene because the pass changes the memory model assumptions seen by later optimizers.

- Integration role:
  - Module pass that iterates functions, only rewriting those whose GC strategy reports `useRS4GC()`.
  - Bridges frontend/IR GC semantics to explicit backend-lowerable IR by turning implicit relocation across safepoints into explicit SSA values.
  - Handles special lowering for `llvm.experimental.deoptimize` and atomic memmove/memcpy intrinsics under GC.

- Risks:
  - This is highly invariant-heavy and assertion-driven; unsupported forms include repeated statepoint insertion, `gcroot`, certain landingpad cases, and unsupported pointer shape transitions.
  - Correctness depends on several multi-step fixups: recomputing liveness after base insertion, deferred RAUW/deletion, and stripping attributes/metadata afterward.
  - The alloca-based relocation repair is robust but expensive and nontrivial.
  - Base-pointer inference across vector/scalar mixes is complicated; there is explicit workaround code for problematic GEP/vector cases.

- Study notes:
  - The pass is easiest to understand as: identify live GC values, infer/live their bases, optionally rematerialize cheap derived values, emit explicit safepoint IR, then repair all downstream uses through relocated SSA.
  - The `BDVState` lattice and conflict-node cloning are the conceptual center of base-pointer synthesis.
  - The final metadata stripping is not cleanup polish; it is required for semantic correctness after statepoints “may touch/free the whole heap”.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SCCP.cpp`
- Purpose: runs sparse conditional constant propagation on a single function, proving constants and dead blocks, simplifying instructions, and pruning infeasible CFG edges.

- Important symbols/configuration:
  - `runSCCP`: constructs `SCCPSolver`, seeds predicate info (`addPredicateInfo`), optionally tracks function returns, marks the entry block executable, tracks arguments from attributes, then solves until `resolvedUndefsIn(F)` reaches a fixed point.
  - Uses `Solver.simplifyInstsInBlock`, `changeToUnreachable`, `removeNonFeasibleEdges`, `removeSSACopies`, and `inferReturnAttributes`.
  - Statistics: `NumInstRemoved`, `NumDeadBlocks`, `NumInstReplaced`.

- Dependencies:
  - Requires `TargetLibraryInfo`, `DominatorTree`, and `AssumptionCache`.
  - Delegates most lattice/propagation mechanics to `Transforms/Utils/SCCPSolver.h`.
  - Uses `DomTreeUpdater` to keep dominance consistent while pruning unreachable code and infeasible edges.

- Integration role:
  - Function pass (`SCCPPass::run`) that preserves dominator-tree analysis on change.
  - Sits at the scalar simplification layer: it combines constant propagation with reachability reasoning instead of doing either in isolation.

- Risks:
  - Dead blocks are not removed immediately; the pass first rewrites their contents to `unreachable` and only deletes blocks when safe.
  - Precision and aggressiveness depend almost entirely on `SCCPSolver`; this file is mostly orchestration and cleanup.
  - The undef-resolution loop is essential; skipping it would miss foldable cases involving lattice refinement around undef.

- Study notes:
  - The pass structure is small because the solver owns the algorithmic complexity.
  - Important output effects are not just constant replacement but also CFG cleanup and inferred return attributes, so treat it as both a dataflow and canonicalization pass.
