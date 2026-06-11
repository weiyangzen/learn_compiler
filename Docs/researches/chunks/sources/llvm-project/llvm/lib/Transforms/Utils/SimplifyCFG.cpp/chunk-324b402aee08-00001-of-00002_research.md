## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyCFG.cpp`

**Purpose:** Implements LLVM’s `SimplifyCFG` utility pass logic for peephole CFG simplification: folding branches/switches, threading known conditions, hoisting/sinking common code, simplifying EH cleanup/resume paths, speculating small blocks, and preserving/updating SSA, debug info, profiling metadata, dominator tree, and sometimes MemorySSA.

**Important symbols/configuration:**
- `SimplifyCFGOpt`: main optimization helper, parameterized by `TargetTransformInfo`, `DomTreeUpdater`, `DataLayout`, loop headers, and `SimplifyCFGOptions`.
- Hidden `cl::opt`s tune behavior: PHI folding thresholds, common-code hoisting/sinking, conditional faulting load/store hoisting, conditional store merging, branch folding thresholds, speculation limits, invoke merging, switch-to-select limits.
- `STATISTIC`s track switch table/bitmap conversions, branch/value folding, hoist/sink counts, speculation, and invoke simplification/merging.
- Key helpers visible here include:
  - value-comparison folding: `isValueEqualityComparison`, `getValueEqualityComparisonCases`, `foldValueComparisonIntoPredecessors`
  - branch folding/threading: `foldBranchToCommonDest`, `foldCondBranchOnValueKnownInPredecessor`, `SimplifyCondBranchToCondBranch`
  - PHI/select conversion: `foldTwoEntryPHINode`, `validateAndCostRequiredSelects`
  - hoist/sink: `hoistCommonCodeFromSuccessors`, `sinkCommonCodeFromPredecessors`
  - EH cleanup: `simplifyResume`, `simplifySingleResume`, `simplifyCommonResume`, `simplifyCleanupReturn`
  - switch canonicalization: `simplifyBranchOnICmpChain`, `turnSwitchRangeIntoICmp`, `eliminateDeadSwitchCases`, `forwardSwitchConditionToPHI`, partial switch-to-select machinery.

**Dependencies:** This file is tightly coupled to LLVM IR and analysis utilities: `BasicBlock`, terminator instructions, PHI nodes, metadata/debug records, `IRBuilder`, `PatternMatch`, `ConstantRange`, `KnownBits`, `TargetTransformInfo`, `AssumptionCache`, `DomTreeUpdater`, `MemorySSAUpdater`, and utilities from `BasicBlockUtils`, `Local`, `Cloning`, and `ValueMapper`.

**Integration role:** The code rewrites IR in-place while preserving CFG correctness. Many transforms update PHI nodes manually, call `removePredecessor`, split predecessors, clone instructions into predecessors, and apply dominator updates. It also preserves or recomputes branch weights using `ProfDataUtils`, handles debug records carefully, and strips UB-implying metadata when speculating instructions.

**Risks and correctness constraints:**
- CFG rewrites are delicate: every edge insertion/deletion must be mirrored in PHI nodes and `DomTreeUpdater`.
- Speculation is guarded by `isSafeToSpeculativelyExecute`, TTI costs, branch probabilities, and UB/poison checks; missed checks could introduce traps or UB.
- Pointer/int folding avoids unstable pointer representations via `DataLayout`.
- Hoisting/sinking calls rejects `nomerge`, `convergent`, inline asm, incompatible callees, musttail mismatches, token types, EH pads, and unsafe memory reorderings.
- Metadata is actively managed: UB-implying metadata is dropped after speculation; branch weights are scaled/fitted; debug locations and assignment markers require special handling.
- EH transforms must respect landingpad/cleanuppad structure and unwind destinations.

**Study notes:**
- Read this as a collection of local CFG rewrite patterns rather than one algorithm.
- Most transforms follow the same shape: prove structural pattern, prove semantic safety/profitability, update PHIs/metadata/DTU, erase old terminator/block.
- `TargetTransformInfo` is central to profitability, especially speculation, selects, branch folding, and conditional load/store faulting.
- Switch handling is broad: dead case removal, icmp-chain-to-switch, switch-range-to-icmp, switch-result-to-select/lookup-table groundwork.
- The chunk ends mid-`removeSwitchAfterSelectFold`, so later switch cleanup and remaining pass driver logic are not visible here.
