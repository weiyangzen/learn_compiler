## `sources/llvm-project/llvm/lib/Transforms/Scalar/IndVarSimplify.cpp`

- **Purpose:** Core loop canonicalization pass for induction variables. It rewrites non-integer IVs, simplifies IV users via `ScalarEvolution`, widens narrow IVs when profitable, replaces loop exit values, canonicalizes exit tests, predicates exits, and performs LFTR (`linearFunctionTestReplace`).
- **Important symbols/configuration:** `IndVarSimplify` owns `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, optional `MemorySSAUpdater`, and a `DeadInsts` cleanup list. Main tunables are `ReplaceExitValue`, `UsePostIncrementRanges`, `DisableLFTR`, `LoopPredication`, `LoopPredicationTraps`, and `AllowIVWidening`. `STATISTIC`s track widening, exit rewrites, LFTR rewrites, extend elimination, and IV elimination.
- **Key implementation pieces:**
  - Floating IV lowering: `maybeFloatingPointRecurrence()`, `tryConvertToIntegerIV()`, `canonicalizeToIntegerIV()`.
  - IV user simplification/widening: `simplifyAndExtend()` with `simplifyUsersOfIV()` and `createWideIV()`.
  - Exit handling: `canonicalizeExitCondition()`, `optimizeLoopExits()`, `predicateLoopExits()`, `rewriteFirstIterationLoopExitValues()`.
  - LFTR: `FindLoopCounter()`, `genLoopLimit()`, `linearFunctionTestReplace()`.
  - Cleanup: `sinkUnusedInvariants()`, dead-inst deletion, final `DeleteDeadPHIs()`.
- **Dependencies/integration:** Deeply coupled to LLVM loop canonical forms and analyses: requires recursive LCSSA and LoopSimplify form, uses `ScalarEvolution` aggressively, updates `MemorySSA` when present, and signals `ShouldRunExtraSimpleLoopUnswitch` when exit predication/simplification enables extra unswitching.
- **Risks/constraints:** Many transforms are gated by poison/undef safety (`hasConcreteDef`, `mustExecuteUBIfPoisonOnPathTo`), nowrap correctness, and SCEV invalidation. Floating-IV conversion is intentionally narrow. Several comments note duplicated reasoning to avoid SCEV caching worse forms.
- **Study notes:** Read `run()` first for phase order. The interesting tension is between getting better SCEV facts and avoiding early SCEV queries that freeze less precise results.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp`

- **Purpose:** IRCE splits a loop into subranges so a “middle” constrained loop executes only where inductive range checks are provably redundant.
- **Important symbols/configuration:** Hidden flags drive profitability and legality: `LoopSizeCutoff`, `MinEliminatedChecks`, `SkipProfitabilityChecks`, `AllowUnsignedLatchCondition`, `AllowNarrowLatchCondition`, `MaxTypeSizeForOverflowCheck`, plus debug-print toggles.
- **Key implementation pieces:**
  - `InductiveRangeCheck` models one check with `Begin`, `Step`, `End`, and the exact `Use` to fold later.
  - Parsing is limited but structured: `parseRangeCheckICmp()`, `parseIvAgaisntLimit()`, `reassociateSubLHS()`, and recursive `extractRangeChecksFromCond()` over `and` trees.
  - Safe-region computation happens in `computeSafeIterationSpace()`, including overflow-aware/scaled boundaries.
  - `calculateSubRanges()` intersects the safe range with the loop’s iteration space and prepares `LoopConstrainer::SubRanges`.
  - Driver `InductiveRangeCheckElimination::run()` estimates trip count, gathers checks, intersects ranges, then delegates CFG cloning/splitting to `LoopConstrainer`.
- **Dependencies/integration:** Depends on `ScalarEvolution`, `LoopStructure::parseLoopStructure`, `LoopConstrainer`, `LoopInfo`, `DominatorTree`, and BPI/BFI for profitability. The function pass pre-normalizes loops with `simplifyLoop()` and `formLCSSARecursively()`, then processes loops via a priority worklist and adds newly created loops back.
- **Risks/constraints:** Pattern support is selective: integer IV checks, mostly `icmp`-based, mostly `and`-composed, no general arithmetic reassociation beyond supported subtraction forms. Overflow logic is intricate; when compile-time proof fails it widens expressions and relies on runtime-style guarding encoded in SCEVs. Profitability is heuristic.
- **Study notes:** The pass is best understood as “recognize safe IV interval -> constrain loop -> fold original check use to true”. `LoopConstrainer` does the structural heavy lifting; this file mostly proves legality.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InferAddressSpaces.cpp`

- **Purpose:** Infers when generic/flat pointers actually always point to one specific address space, then rewrites address expressions and users to exploit target-specific memory spaces.
- **Important symbols/configuration:** `AssumeDefaultIsFlatAddressSpace` can force AS0 flat behavior for testing. `UninitializedAddressSpace` is the top lattice element. Core maps are `ValueToAddrSpaceMapTy` (definition-level inference) and `PredicatedAddrSpaceMapTy` (use-level inference from `assume` predicates).
- **Key implementation pieces:**
  - Recognition: `isAddressExpression()` and `getPointerOperands()` cover arguments, `phi`, `bitcast`, `addrspacecast`, `gep`, `select`, `ptrmask`, and some `inttoptr` patterns.
  - Safety around ptr-int casts: `isNoopPtrIntCastPair()`, `getIntToPtrPointerOperand()`, `collectIntToPtrPointerOperand()`, with TTI hooks for preserved bits/no-op AS casts.
  - Data-flow inference: `collectFlatAddressExpressions()` builds a postorder over the relevant use-def slice; `inferAddressSpaces()` iterates to fixed point; `updateAddressSpace()` performs lattice joins and consults `AssumptionCache` via `getPredicatedAddrSpace()`.
  - Rewriting: `clone*WithNewAddressSpace()`, poison placeholders for cyclic PHIs, `rewriteWithNewAddressSpaces()`, and specialized user rewriting for memory ops and intrinsics.
- **Dependencies/integration:** Strongly target-dependent: relies on `TargetTransformInfo` for flat AS, assumed/predicated AS, no-op AS casts, preserved masks, intrinsic rewriting. Also uses `AssumptionCache`, optional `DominatorTree`, `ValueTracking`, and `ValueMapper`. Both legacy and new-PM wrappers preserve CFG; new PM also preserves `DominatorTreeAnalysis` on change.
- **Risks/constraints:** Conservative on constants and non-flat-to-non-flat casts, selective intrinsic support, vector `inttoptr` rejection, and subtle poison-cycle repair in rewritten PHI graphs. Correctness depends heavily on target hooks matching real pointer-bit semantics.
- **Study notes:** The two-phase design from the file header is accurate: first infer through a lattice, then rewrite with cycle-breaking poison. The predicated-AS path from `assume` is a notable extension beyond simple def-use inference.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InferAlignment.cpp`

- **Purpose:** Strengthens alignment metadata/attributes for memory operations using preferred ABI alignment, known trailing-zero bits, and same-base-pointer propagation.
- **Important symbols/configuration:** Main worker is `tryToImproveAlign()`, parameterized by a callback that computes a better `Align`. `inferAlignment()` runs two passes: preferred alignment enforcement first, then inference from known bits and base-pointer relationships.
- **Key implementation pieces:**
  - Generic load/store handling via `getLoadStorePointerOperand`, `getLoadStoreAlignment`, `setLoadStoreAlignment`.
  - Canonical integer-mask simplifications: if `and (ptrtoint p), C` or `trunc (ptrtoint p)` is dominated by stronger proven alignment, the expression can collapse to `null` or the unmasked operand.
  - Intrinsic support is limited to `masked_load` / `masked_store` alignment attributes.
  - Base-pointer propagation keeps a per-basic-block `DenseMap<Value*, Align>` keyed by stripped base pointer and derives better alignments from constant offsets.
- **Dependencies/integration:** Uses `AssumptionCache`, `DominatorTree`, `ValueTracking::computeKnownBits`, `tryEnforceAlignment`, `DataLayout`, and `PatternMatch`. The pass returns `PreservedAnalyses::all()` because it only refines attributes/metadata and folds some local expressions.
- **Risks/constraints:** Propagation is only intra-basic-block, intentionally avoiding cross-block dominance complexity. Memory intrinsic handling is narrow. The ptrtoint/and/trunc folds rely on alignment implying zero low bits, so this file is partly an analysis pass and partly a small canonicalizer.
- **Study notes:** The ordering matters: first try to enforce preferred type alignment, then use that improved state to infer even stronger facts from known bits and same-base-pointer observations.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InstSimplifyPass.cpp`

- **Purpose:** Iteratively applies `simplifyInstruction()` and dead-instruction deletion across a function until no newly exposed simplifications remain.
- **Important symbols/configuration:** `runImpl()` is the real pass logic. It keeps two work sets (`S1`, `S2`) so only users of recently simplified instructions are revisited after the first full sweep. `NumSimplified` counts successful simplifications.
- **Key implementation pieces:**
  - Skips unreachable basic blocks using the dominator tree because unreachable IR can be malformed for simplification assumptions.
  - Deletes trivially dead instructions eagerly and also after simplification/RAUW if an instruction becomes dead.
  - Uses `WeakTrackingVH` for per-block dead lists before calling `RecursivelyDeleteTriviallyDeadInstructions`.
- **Dependencies/integration:** Needs `SimplifyQuery` populated with `DataLayout`, `TargetLibraryInfo`, `DominatorTree`, and `AssumptionCache`. Both legacy and new-PM adapters preserve CFG only.
- **Risks/constraints:** This is deliberately local simplification, not CFG restructuring. Effectiveness depends on instruction-level simplifiers and may require several rounds. Reachability filtering is important for soundness on weird unreachable IR.
- **Study notes:** This file is mostly a driver around `Analysis/InstructionSimplify.h`; most semantic behavior lives outside this pass.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/JumpTableToSwitch.cpp`

- **Purpose:** Detects small constant-function jump tables feeding indirect calls and expands them into explicit `switch`-based direct calls.
- **Important symbols/configuration:** Profitability is controlled by `JumpTableSizeThreshold` and `FunctionSizeThreshold`. `NumEligibleJumpTables` and `NumJumpTablesConverted` track coverage/conversion.
- **Key implementation pieces:**
  - `parseJumpTable()` looks for `load (gep @global_table, index)` where the table is a constant `GlobalVariable`; it uses `collectOffset()` and `ConstantFoldLoadFromConst()` to enumerate target functions and rejects declarations / large callees.
  - `expandToSwitch()` splits the block at the indirect call, creates a default unreachable block, emits one direct-call block per target, and creates a result PHI when the call is non-void.
  - Profile handling is nontrivial: indirect-call VP metadata is translated into switch branch weights using GUID lookup (`AssignGUIDPass` metadata or IRPGO naming helpers), with unknown-weight fallback when needed.
- **Dependencies/integration:** Uses `DomTreeUpdater`, optional cached DT/PDT, `OptimizationRemarkEmitter`, constant folding, profiling utilities, and branch-weight helpers. The pass scans function blocks, transforms matching `CallInst`s, and preserves DT/PDT only if they were available and updated.
- **Risks/constraints:** Matching is intentionally narrow: only simple indirect `CallInst`s, not `musttail`, through simple non-atomic/non-volatile loads from a constant jump table. Profitability is heuristic and based on table/callee size, not a full cost model.
- **Study notes:** The interesting part is metadata preservation: semantic lowering is straightforward, but profile/value-profile remapping is what makes the transform production-quality rather than just a structural rewrite.
