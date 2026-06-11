## `sources/llvm-project/llvm/lib/CodeGen/MachineBlockPlacement.cpp`
- Purpose: implements machine-level basic block layout, building contiguous `BlockChain`s to improve fallthrough, locality, and loop layout while mostly preserving CFG/topological structure unless branch probabilities justify breaking it.
- Important symbols/config: `BlockChain`, `MachineBlockPlacement`, `ComputedEdges`, `BlockToChain`, `TailDup`, `PreferredLoopExit`; many hidden knobs steer heuristics, including alignment (`align-all-blocks`, `align-all-nofallthru-blocks`), CFG-cost cutoffs (`block-placement-predecessor-limit`, `block-placement-exit-block-bias`), tail duplication (`tail-dup-placement-*`, `triangle-chain-count`), loop outlining (`loop-to-cold-block-ratio`), rotation modeling (`precise-rotation-cost`, `misfetch-cost`, `jump-inst-cost`), and ext-TSP (`ext-tsp-block-placement-max-blocks`, `apply-ext-tsp-for-size`).
- Dependencies: consumes `MachineBranchProbabilityInfo`, `MBFIWrapper`, `MachineLoopInfo`, optional `MachinePostDominatorTree`, `ProfileSummaryInfo`, `TargetInstrInfo`, `TargetLoweringBase`; invokes `TailDuplicator`, `BranchFolder`, and `Transforms/Utils/CodeLayout` ext-TSP helpers.
- Integration role: `run()` initializes thresholds, optionally precomputes triangle chains, builds loop/function chains, may redo layout after branch folding, optionally replaces the heuristic layout with ext-TSP, then finalizes branches and alignment. File also defines both legacy/new-PM pass entry points plus `MachineBlockPlacementStats` for post-layout branch statistics.
- Risks: heavy mutation of CFG/layout state makes iterator/map consistency delicate, especially around `maybeTailDuplicateBlock` removal callbacks and loop filter updates; several heuristics are conservative fallbacks rather than proofs; compile-time blowups are mitigated with `PredecessorLimit`; `run()` always returns `true`, so pass managers cannot distinguish no-op layouts.
- Study notes: the file’s core flow is `buildLoopChains` -> `buildCFGChains` -> `optimizeBranches` -> `alignBlocks`; the most nontrivial logic is successor choice (`selectBestSuccessor`), tail-dup profitability (`isProfitableToTailDup`), trellis/triangle handling, and loop rotation with/without profile.

## `sources/llvm-project/llvm/lib/CodeGen/MachineBranchProbabilityInfo.cpp`
- Purpose: thin machine analysis exposing edge probabilities already stored on `MachineBasicBlock` successors.
- Important symbols/config: hidden thresholds `StaticLikelyProb` and `ProfileLikelyProb`; `MachineBranchProbabilityAnalysis`, `MachineBranchProbabilityInfoWrapperPass`, `MachineBranchProbabilityPrinterPass`; `isEdgeHot()` uses `StaticLikelyProb`.
- Dependencies: relies on `MachineBasicBlock::getSuccProbability`; analysis itself computes nothing from CFG/profile data in this file.
- Integration role: foundational query layer used by placement and other codegen passes for hot-edge tests and exact edge probabilities; printer pass dumps per-edge probabilities for diagnostics.
- Risks: `getEdgeProbability(Src, Dst)` does a linear successor search; correctness depends entirely on successor probabilities being populated elsewhere.
- Study notes: invalidation is explicitly stateless (`preservedWhenStateless`), so this analysis is cheap and effectively a view over current `MachineBasicBlock` metadata.

## `sources/llvm-project/llvm/lib/CodeGen/MachineCFGPrinter.cpp`
- Purpose: emits machine CFGs as DOT files for debugging/visualization.
- Important symbols/config: hidden CLI options `mcfg-func-name`, `mcfg-dot-filename-prefix`, and `dot-mcfg-only`; helper `writeMCFGToDotFile`; `DOTMachineFuncInfo` is the graph adapter.
- Dependencies: uses `GraphWriter`, `MachineCFGPrinter.h`, `MachinePassManager`, and `MachineFunctionPass`.
- Integration role: exposed as both legacy and new-PM passes; preserves analyses/CFG and only performs side-effecting file output.
- Risks: filename is derived directly from prefix + function name; write failures only report to `errs()`, with no hard failure or retry.
- Study notes: filtering is substring-based (`contains`), so the pass is intended for targeted debugging, not batch-quality reporting.

## `sources/llvm-project/llvm/lib/CodeGen/MachineCSE.cpp`
- Purpose: performs machine SSA common subexpression elimination, plus a simple PRE step that hoists equivalent computations to make later CSE possible.
- Important symbols/config: `MachineCSEImpl`, scoped value numbering table `VNT`, `PREMap`, `ScopeMap`, `PerformTrivialCopyPropagation`, `ProcessBlockCSE`, `PerformSimplePRE`; hidden knobs `csuses-threshold` and `aggressive-machine-cse`.
- Dependencies: requires machine SSA, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`; uses `ScopedHashTable`, dominance DFS, and target hooks such as `isAsCheapAsAMove()` and `getMachineCSELookAheadLimit()`.
- Integration role: walks dominator scopes, propagates trivial copies to expose CSEs, optionally commutes instructions to match expressions, handles limited physreg-sensitive CSE, then does register replacement and dead MI deletion; preserves CFG/MDT/MBFI/loop info.
- Risks: profitability is heuristic and pressure-aware only approximately; physreg reuse is intentionally conservative and mostly local/sole-predecessor; only invariant/dereferenceable loads are eligible; PRE may create dead instructions that are expected to be cleaned later; nonlocal convergent CSE/PRE is blocked conservatively.
- Study notes: the safety boundary is in `isCSECandidate`, `hasLivePhysRegDefUses`, and `PhysRegDefsReach`; the profitability boundary is `isProfitableToCSE` and `isProfitableToHoistInto`.

## `sources/llvm-project/llvm/lib/CodeGen/MachineCheckDebugify.cpp`
- Purpose: verifies MIR debugify output by checking that synthetic line locations and variables injected earlier are still present after codegen passes.
- Important symbols/config: module pass `CheckDebugMachineModule`; metadata contract `llvm.mir.debugify` with exactly two operands (`NumLines`, `NumVars`); tracks missing entries with `BitVector`.
- Dependencies: uses `MachineModuleInfoWrapperPass` to reach `MachineFunction`s, and inspects `DebugLoc` plus `DILocalVariable` on machine instructions.
- Integration role: purely diagnostic validation pass; prints warnings per missing line/variable and a final `PASS`/`FAIL`.
- Risks: assumes debugify variable names are numeric strings, ignores `DBG_INSTR_REF`, and treats missing/empty `DebugLoc` as warnings rather than hard verifier failures.
- Study notes: it skips `dbg_value` when checking line coverage, but only `dbg_value` contributes variable coverage, so line and variable integrity are validated via separate scans.

## `sources/llvm-project/llvm/lib/CodeGen/MachineCombiner.cpp`
- Purpose: target-driven machine instruction combining on SSA code, using trace/scheduling metrics to avoid worsening critical-path depth or resource pressure, with special cases for loop throughput and code size.
- Important symbols/config: `MachineCombiner`, `combineInstructions`, `getDepth`, `getLatency`, `improvesCriticalPathLen`, `preservesResourceLen`, `insertDeleteInstructions`; hidden knobs `machine-combiner-inc-threshold`, `machine-combiner-dump-subst-intrs`, `machine-combiner-verify-pattern-order`.
- Dependencies: strong target coupling through `TargetInstrInfo`, `TargetSchedModel`, `MachineTraceMetrics`, `MachineLoopInfo`, `RegisterClassInfo`, optional `LazyMachineBlockFrequencyInfo`/`ProfileSummaryInfo`.
- Integration role: for each instruction, asks target hooks for candidate patterns and replacement sequences (`getMachineCombinerPatterns`, `genAlternativeCodeSequence`, `finalizeInsInstrs`), then accepts the first sequence that satisfies throughput/size/path/resource objectives and updates trace data incrementally when blocks are large.
- Risks: only the first profitable pattern is applied, so target pattern ordering matters; incremental trace updates leave only prefix depth data accurate until invalidation; profitability checks depend on schedule-model fidelity; register-pressure reduction is currently a stub that returns `true`.
- Study notes: the pass is mostly a policy shell around target hooks; the LLVM-owned logic is in evaluating alternative sequences against trace depth, latency slack, and resource length.

## `sources/llvm-project/llvm/lib/CodeGen/MachineConvergenceVerifier.cpp`
- Purpose: supplies `MachineSSAContext` specializations for the generic convergence verifier over machine IR.
- Important symbols/config: specialization of `GenericConvergenceVerifier<MachineSSAContext>`; maps `TargetOpcode::CONVERGENCECTRL_ENTRY/ANCHOR/LOOP` to convergence op kinds; records token uses in `Tokens`.
- Dependencies: uses `MachineRegisterInfo`, `MachineSSAContext`, and the generic IR-side verifier implementation.
- Integration role: validates that convergence-control tokens are explicitly defined, uniquely defined, consumed only by convergent instructions, and that an instruction uses at most one such token.
- Risks: `isInsideConvergentFunction()` always returns `true` because `MachineFunction` lacks a convergent-function property, so function-level convergence context is not checked here.
- Study notes: token discovery is purely register-definition based (`getUniqueVRegDef`), so malformed non-unique token defs are rejected early by verifier checks.
