## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp`

Partial chunk of LLVM’s `SimplifyCFG` implementation focused on switch, branch, duplicate-block, indirect branch, landing pad, and UB-driven CFG simplifications.

**Purpose**

This code rewrites LLVM IR control flow into simpler or more optimizable forms. The visible portion handles switch-to-select/table/arithmetic transforms, switch range reduction, duplicate switch/predecessor arm merging, conditional branch folding, indirect branch cleanup, landing pad merging, and removing edges that would immediately introduce undefined behavior.

**Important Symbols And Logic**

- `trySwitchToSelect()` detects switches that only feed PHIs in a common successor with at most two unique constant results, then replaces the switch with a `select`.
- `SwitchReplacement` models alternatives for switch-result materialization:
  - `SingleValueKind`: all table entries equal.
  - `LinearMapKind`: result is `index * multiplier + offset`.
  - `BitMapKind`: packed integer table loaded by shift/mask.
  - `LookupTableKind`: private constant global array plus indexed load.
- `simplifySwitchLookup()` converts suitable switches feeding PHIs into lookup tables, bitmaps, or arithmetic mappings. It accounts for default handling, holes, masks, branch weights, table density, legal types, `no-jump-tables`, and early-pipeline restrictions.
- `reduceSwitchRange()` rewrites sparse regularly spaced switches into denser switches using subtraction and `llvm.fshl` rotate behavior.
- `simplifySwitchWhenUMin()` simplifies switches over `umin(x, C)` by removing dead cases and possibly replacing unreachable default with the `C` case.
- `simplifySwitchOfPowersOfTwo()` rewrites power-of-two case switches to switch on `cttz(condition)`, with optional `ctpop == 1` guard for reachable defaults.
- `simplifySwitchOfCmpIntrinsic()` folds switches over `ucmp/scmp` intrinsic results into an `icmp` plus conditional branch when destinations permit.
- `EqualBBWrapper`, `mergeIdenticalBBs()`, `simplifyDuplicateSwitchArms()`, and `simplifyDuplicatePredecessors()` identify and merge empty unconditional-branch blocks with equivalent successors and matching successor PHI inputs.
- `simplifyIndirectBr()` removes invalid or duplicate indirect branch destinations, converts zero-destination branches to `unreachable`, one-destination branches to direct branches, and preserves adjusted branch weights.
- `tryToMergeLandingPad()` merges identical empty landing pad blocks that branch to the same successor without needing PHIs.
- `mergeNestedCondBranch()` combines mirrored nested conditional branches into one branch using XOR of conditions.
- `simplifyCondBranch()` orchestrates conditional-branch-specific reductions including value-comparison folding, implied-condition folding, common-destination folding, hoisting, speculative execution, predecessor threading, conditional store merging, and nested branch merging.
- `passingValueIsAlwaysUndefined()` detects whether replacing a PHI/instruction value with null or undef would inevitably cause UB through uses such as load/store/call/div/rem/nonnull/noundef returns.
- `removeUndefIntroducingPredecessor()` removes or redirects predecessors whose incoming PHI values would immediately cause UB.
- `simplifyOnce()` is the main per-basic-block dispatcher for visible simplifications.
- `SimplifyCFGOpt::run()` repeatedly calls `simplifyOnce()` while resimplification is requested.
- Public entry point: `llvm::simplifyCFG(...)`.

**Dependencies And Integration**

This code relies heavily on LLVM IR classes and utilities: `BasicBlock`, `SwitchInst`, `BranchInst`, `PHINode`, `IRBuilder`, `ConstantInt`, `DataLayout`, `TargetTransformInfo`, `DomTreeUpdater`, `DominatorTree`, `AssumptionCache`, intrinsic builders, branch-weight metadata helpers, and CFG utilities such as predecessor/successor iteration.

The transformations integrate with dominance maintenance through `DomTreeUpdater`, profile metadata through branch-weight extraction/fitting, target legality through `TTI` and `DataLayout`, and broader SimplifyCFG pass behavior through `SimplifyCFGOptions`.

**Risks And Subtleties**

- Dominator updates are manually accumulated; missed insert/delete updates can corrupt later analyses.
- Switch lookup-table formation must avoid illegal target types, sparse tables, early-pipeline pessimization, and `no-jump-tables`.
- Poison/undef/default handling is delicate, especially for lookup table holes and linear-map detection.
- Branch-weight preservation is nontrivial when collapsing switches, adding guards, or splitting default probability.
- Several transforms deliberately avoid canonical loop disruption under `NeedCanonicalLoop`.
- UB-based edge removal must prove immediate UB along the same block without intervening control-flow-altering instructions.
- Duplicate block merging depends on successor PHI incoming values; the custom wrapper precomputes PHI maps to avoid compile-time blowups.
- Some transforms are intentionally conservative around EH pads, address-taken blocks, volatile memory, vector GEPs, illegal integer widths, and fuzzing/early optimization modes.

**Study Notes**

This chunk is a good example of LLVM’s CFG simplification style: each local rewrite is guarded by legality, profitability, analysis-preservation, and metadata-maintenance checks. The switch code is especially central: it can lower control flow into arithmetic, bit operations, global lookup tables, selects, or denser switches depending on target costs and IR shape. The final `simplifyOnce()` dispatcher shows the pass ordering: remove dead/unreachable structure first, simplify PHIs and predecessors, then dispatch by terminator kind and request another iteration when a rewrite may enable more cleanup.
