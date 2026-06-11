## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`

This chunk is the front half of LLVM’s Bottom-Up SLP vectorizer implementation. It defines pass-level knobs, core utility predicates, tree/vectorization state, operand matching heuristics, and much of the scheduling model used before actual vector emission. The pass groups isomorphic scalar operations, builds a vectorizable tree through use-def chains, estimates profitability, schedules safe bundles, and later emits vector IR.

Important configuration includes many hidden `cl::opt` controls: `vectorize-slp`, `slp-revec`, cost thresholding, horizontal reduction toggles, schedule budget, min/max vector register size, recursion/lookahead depth, strided load/store controls, non-power-of-2 vectorization, copyable element vectorization, and loop-aware cost scaling via `slp-cost-loop-trip-count` and `slp-per-lane-gather-scale`.

Key helper functions establish legality and shape:
- `isValidElementType`, `getValueType`, `getNumElements`, `getWidenedType` normalize scalar/vector element handling.
- `getFullVectorNumberOfElements` / `getFloorFullVectorNumberOfElements` query `TargetTransformInfo` legalization shape.
- Shuffle helpers like `getShufflevectorNumGroups`, `calculateShufflevectorMask`, `isFixedVectorShuffle`, `addMask`, `inversePermutation`, and `reorderScalars` build or reason about vector shuffle masks.
- `getSameOpcode` and `InstructionsState` decide whether a scalar bundle is structurally compatible, including alternate opcodes, swapped compares, vectorizable calls, and “copyable” instructions.
- `BinOpSameOpcodeHelper` recognizes interchangeable integer binops such as `shl x, 1` vs `add x, x`, `mul power-of-two` vs shift, and identity operations.
- Scheduling shortcuts such as `doesNotNeedToBeScheduled`, `areAllOperandsNonInsts`, and `isUsedOutsideBlock` avoid heavy scheduling for trivially placeable nodes.

The central visible class is `slpvectorizer::BoUpSLP`. It owns the vectorization tree, cost model entry points, legality checks, reordering, gather optimization, strided-load/store analysis, external-use extraction, and scheduling state. Important nested symbols include:
- `TreeEntry`: one SLP graph node, with states such as `Vectorize`, `NeedToGather`, `ScatterVectorize`, `StridedVectorize`, `CompressVectorize`, `CombinedVectorize`, and `SplitVectorize`.
- `LookAheadHeuristics`: scores candidate lane pairings using loads, extracts, constants, splats, opcode compatibility, and recursive operand matching.
- `VLOperands`: stores operands by operand-index and lane, then greedily reorders them to improve vectorizability while respecting commutativity and accumulated path operation constraints.
- `ScheduleEntity`, `ScheduleData`, `ScheduleBundle`, `ScheduleCopyableData`, and `BlockScheduling`: model dependency-aware instruction bundling, including memory/control dependencies and special handling for copyable virtual instructions.

Dependencies are broad LLVM IR/analysis infrastructure: `AliasAnalysis`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `DemandedBits`, `TargetTransformInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `IRBuilder`, vector utilities, pattern matching, and debug/statistic support. The implementation is tightly coupled to LLVM IR instruction classes, TTI cost/legalization APIs, AA memory dependence checks, and SCEV loop/trip-count reasoning.

Integration role: this file implements the optimization pass backend behind `llvm/Transforms/Vectorize/SLPVectorizer.h`. It uses target and analysis results to decide whether scalar instruction groups can become vector instructions, gathers, shuffles, masked/scatter operations, strided memory operations, or reductions. It also records deleted instructions conservatively and defers actual deletion to avoid stale alias-cache pointer collisions.

Risks and sharp edges visible in this chunk:
- Many profitability decisions depend on target hooks; incorrect TTI responses can cause poor vectorization choices.
- Operand reordering is heuristic and greedy, so local scores may miss globally better layouts.
- Alias and scheduling logic is complex; bugs can cause illegal reordering across memory/control dependencies.
- Copyable/interchangeable instruction handling expands the matching surface and has subtle use-before-def and dependency risks.
- Non-power-of-2, ReVec, strided memory, and per-lane loop scaling are optional paths with higher modeling complexity.
- Several compile-time guards exist (`UsesLimit`, schedule budget, alias-check limits, recursion/lookahead depth), indicating known risk of compile-time blowups.

Study notes: read this chunk as the data model and legality/scoring layer before vector emission. The most important path to trace is: candidate scalar list -> `getSameOpcode` / `InstructionsState` -> operand reordering via `VLOperands` -> `BoUpSLP::buildTree` / `TreeEntry` creation -> scheduling with `BlockScheduling` -> cost and later vectorization. Understanding `TreeEntry::State`, `InstructionsState`, and `ScheduleBundle` is prerequisite for later chunks.
