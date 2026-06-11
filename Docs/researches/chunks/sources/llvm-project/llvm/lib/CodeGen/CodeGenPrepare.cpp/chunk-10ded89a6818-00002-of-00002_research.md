## `sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp`

**Purpose:** This chunk contains late IR-to-codegen preparation transforms: reshaping GEPs, PHIs, extensions, selects, vector/scalar transitions, switches, stores, branches, debug records, and pseudo probes so later instruction selection can produce better target code.

**Important symbols/configuration:**
- `CodeGenPrepare::splitLargeGEPOffsets()` rewrites large-offset GEP groups by creating new pointer bases with `CreatePtrAdd`, using `TargetLowering::getPreferredLargeGEPBaseOffset()` and `isLegalAddressingMode()`.
- `optimizePhiType()` / `optimizePhiTypes()` convert connected PHI/load/store/bitcast islands to a target-preferred type via `TLI->shouldConvertPhiType()`.
- `optimizeExt()`, `performAddressTypePromotion()`, `optimizeExtUses()`, and `optimizeLoadExt()` promote/sink extensions, form ext-loads, and insert masks after loads when target lowering can fold them.
- `optimizeSelectInst()` expands profitable scalar `select` sequences into branches/PHIs, freezes the condition, optionally sinks expensive operands, and updates CFG analyses.
- `optimizeShiftInst()` and `optimizeFunnelShift()` turn vector shift-by-select into select-of-shifts when scalar vector shifts are cheaper.
- `optimizeShuffleVectorInst()` rewrites splat shuffles to target-preferred scalar element types.
- `VectorPromoteHelper` supports pushing `extractelement` down through scalar arithmetic so `store(extractelement)` can combine.
- `splitMergedValStore()` splits merged integer stores into narrower stores when target lowering says multiple stores are cheaper.
- `tryUnmergingGEPsAcrossIndirectBr()` rewrites related GEP chains across `indirectbr` edges to reduce live values/register pressure.
- `optimizeBranch()` rewrites some compares against constants into compares against zero when the target prefers that form.
- `optimizeInst()` is the central per-instruction dispatcher for the visible transforms.
- `optimizeBlock()` repeatedly scans a block, handles bitreverse idiom recognition, and may duplicate returns for tail-call optimization.
- `placeDbgValues()` and `fixupDbgVariableRecord()` repair debug locations after sinking/moving values.
- `splitBranchCondition()` splits `and`/`or` branch conditions into multiple conditional branches for cheap-jump targets.

**Dependencies:** Heavy use of LLVM IR APIs (`Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `GetElementPtrInst`, `SwitchInst`, `SelectInst`, `DbgVariableRecord`), analysis/target interfaces (`TargetLowering`, `TargetTransformInfo`, `DataLayout`, `DominatorTree`, `DomTreeUpdater`, `LoopInfo`, `BlockFrequencyInfo`, `ProfileSummaryInfo`), pattern matching helpers (`match`, `m_*`), and utility containers (`SmallVector`, `SmallPtrSet`, `DenseMap`, `SetVector`). CFG edits depend on helpers such as `SplitBlockAndInsertIfThenElse`, `SplitEdge`, and PHI repair utilities.

**Integration role:** This is the target-aware cleanup and profitability layer before instruction selection. It deliberately reverses or reshapes canonical IR when the backend prefers a different form, such as address-mode-friendly GEPs, extloads, branchable selects, split stores, zero compares, or store/extract combinations. `optimizeInst()` plugs these transforms into the block walk, while `FreshBBs`, `InsertedInsts`, `RemovedInsts`, and `CurInstIterator` coordinate reprocessing and avoid transform interference.

**Risks:**
- Many transforms alter CFG or dominance-sensitive uses; correctness depends on precise updates to `DTU`, `LI`, PHIs, debug records, and current iterators.
- Poison/UB handling is subtle: select-to-branch freezes conditions; promoted arithmetic avoids dangerous RHS division/rem; shifted/truncated users drop NSW where needed; GEP nowrap flags are intersected after unmerging.
- Address and type transforms rely on target hooks. Incorrect target legality/profitability answers can produce worse code or invalid lowering assumptions.
- Large-offset GEP splitting uses signed constants with implicit truncation, explicitly marked with a TODO referencing possible truncation concerns.
- Scalable vectors are intentionally rejected in some store-splitting paths; extending those transforms needs extra care.
- In `splitBranchCondition()`, scaled branch weights are computed into `NewTrueWeight`/`NewFalseWeight`, but the visible metadata calls pass the original weights; this should be verified in the full file/history.

**Study notes:** Read this chunk as a collection of late, target-specific IR shape repairs rather than generic simplifications. The key recurring pattern is: identify an IR idiom, query `TLI`/`TTI` for target desirability, rewrite locally, then preserve analysis/debug/iterator state. Pay special attention to safeguards around one-use checks, same-block restrictions, legality hooks, metadata copying, PHI updates, and poison-preserving rewrites.
