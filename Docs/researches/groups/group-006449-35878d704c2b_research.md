## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.cpp`
- Implements the AMDGPU/GCN machine hazard recognizer used both as a scheduler query engine and as an instruction-fixup pass that inserts `S_NOP`, `V_NOP`, `S_WAITCNT*`, `S_MOV_B32`, `S_SETPRIO`, and similar workaround instructions.
- Key runtime/config knobs are hidden CLI options `amdgpu-mfma-padding-ratio`, `amdgpu-snop-padding`, and `amdgpu-wmma-vnop-hoisting`, plus statistics for WMMA hoisting success/failure.
- Core state is `EmittedInstrs`, `CurrCycleInstr`, subtarget/scheduler model references, optional `MachineLoopInfo`, and soft-clause tracking (`ClauseUses`/`ClauseDefs`). `MaxLookAhead` is AGPR-sensitive and controls hazard history depth.
- Main integration points are `getHazardType`, `PreEmitNoops`, `AdvanceCycle`, `ShouldPreferAnother`, and `fixHazards`. The file distinguishes “hazard recognizer mode” from passive scheduler inspection mode; some hazards only report, while others actively mutate MIR.
- Hazard coverage is broad: SMRD/VMEM/VALU/DPP/div-fmas/readlane-writelane/setreg/getreg/RFE/M0/inline-asm/NSA-to-VMEM/FP-atomic-to-denorm/MAI(MFMA/WMMA/XDL)/permlane/export-priority/LDS-direct/scratch-base forwarding. Many checks are subtarget-gated through `GCNSubtarget`.
- Cross-block analysis helpers `hasHazard` and `getWaitStatesSince` walk predecessor CFGs with customizable hazard/expiry/state-update callbacks, which is the backbone for non-local hazard detection.
- Several fixups are more than simple stalls: WMMA V_NOP hoisting to loop preheaders, `waitvdst` / `waitvsrc` operand rewriting on LDSDIR, bundled `S_GETPC_B64` offset repair, and synthetic register moves/swaps for the shift64 high-register bug.
- Risks/study notes: this is a dense matrix of hardware-specific rules with many hardcoded wait-state constants and schedule-latency assumptions. It is easy to break by changing opcode properties, named operands, or scheduler latencies. Inline asm is intentionally conservative. Bundle handling and “preserve history but cap lookahead” logic are subtle and worth tracing with `AdvanceCycle`/`processBundle`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.h`
- Declares `GCNHazardRecognizer`, a final `ScheduleHazardRecognizer` implementation for GCN.
- Important API surface: `EmitInstruction`, `getHazardType`, `getHazardWaitStates`, `PreEmitNoops`, `AdvanceCycle`, `ShouldPreferAnother`, and `Reset`. These are the scheduler-facing hooks.
- Important internal abstractions are callback typedefs `IsHazardFn`, `IsExpiredFn`, and `GetNumWaitStatesFn`, which support the generic backward-scanning helpers implemented in the `.cpp`.
- State/config members mirror the implementation: scheduler mode bit, emitted-instruction history, `MachineFunction`/subtarget/instr-info/register-info/sched-model references, optional loop info for WMMA hoisting, LDS-branch-VMEM fixup enablement, and mutable clause bitvectors.
- The private method list reveals the scope: hazard checks for many instruction classes plus fixup helpers for VMEM/SMEM/WMMA/MAI/export/`S_GETREG`/scratch-base issues.
- Integration role: this header is the contract between AMDGPU scheduling passes and the hazard logic; most other scheduler code only needs this interface, not the hazard details.
- Risks/study notes: the class is stateful and mutable even in nominally query-style operations, so call ordering matters. The declaration count also signals that reading the implementation by category rather than top-to-bottom is more tractable.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNILPSched.cpp`
- Implements a standalone bottom-up ILP-oriented scheduler over `ScheduleDAG` SUnits, exported as `makeGCNILPScheduler`.
- Core data structures are `PendingQueue`, `AvailQueue`, current cycle tracking, and a per-node Sethi-Ullman number cache (`SUNumbers`).
- `CalcNodeSethiUllmanNumber` computes a register-pressure-biased priority metric from predecessors; `getNodePriority` special-cases pure producers/consumers such as stores or nodes without register defs/uses.
- Candidate ranking combines several heuristics: critical path (`depth`/`height` and `Latency` via `BUCompareLatency`), Sethi-Ullman number, closeness to scheduled successors, and a “scratch” estimate based on predecessor count.
- The scheduler mutates `SUnit` scheduling state (`height`, `NumSuccsLeft`, `isScheduled`) while building the schedule, then restores the original DAG from a full saved copy at the end. That preservation step is central to safe integration.
- Integration role: this is one backend used by `GCNIterativeScheduler` for regions that want higher ILP while still checking occupancy/reg-pressure after the fact.
- Risks/study notes: the implementation explicitly assumes `SUnit` can be copied/restored by value. Heuristics are fixed constants (`MaxReorderWindow = 6`) and do not directly model target register pressure or hazards. Control dependencies are mostly ignored in priority calculations.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.cpp`
- Implements the region-based “meta-scheduler” for AMDGPU, built on `ScheduleDAGMILive`. It collects schedulable regions, computes their pressure, tries alternate schedules, and commits the best acceptable one.
- Debug-only helpers `printRegion`, `printLivenessInfo`, `printSchedResult`, and `printSchedRP` expose the intended analysis workflow: inspect region boundaries, live-in/live-out pressure, then compare before/after pressure.
- `swapIGLPMutations` conditionally replaces DAG mutations with IGLP-specific mutations when mutation-only instructions are present, so DAG construction is scheduling-phase-sensitive.
- Nested RAII helpers matter: `BuildDAG` constructs and tears down a per-region DAG and collects top/bottom roots; `OverrideLegacyStrategy` temporarily swaps in a legacy `MachineSchedStrategy`, schedules, and can restore original region order if the result is rejected.
- `scheduleRegion` is the commit path: it physically reorders `MachineInstr`s, updates `LiveIntervals`, clears/recomputes undef/dead lane liveness metadata, and re-interleaves debug values when needed.
- Strategy flows are distinct: `scheduleMinReg` uses `makeMinRegSchedule`, `scheduleLegacyMaxOccupancy` can try occupancy improvement then run legacy scheduling (sometimes twice), and `scheduleILP` uses `makeGCNILPScheduler` but rejects schedules that drop below target occupancy unless a saved min-reg schedule is available.
- Integration role: this file is the coordinator between DAG construction, pressure modeling (`GCNRegPressure` / `GCNUpwardRPTracker`), alternative scheduling algorithms, and occupancy constraints stored in `SIMachineFunctionInfo`.
- Risks/study notes: there are explicit comments about `placeDebugValues` incorrectly mutating `RegionEnd`, so region bookkeeping is fragile. The code optimizes under occupancy constraints rather than pure throughput, meaning “better-looking” schedules may be intentionally discarded.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.h`
- Declares `GCNIterativeScheduler`, a `ScheduleDAGMILive` subclass with four strategy modes: `SCHEDULE_MINREGONLY`, `SCHEDULE_MINREGFORCED`, `SCHEDULE_LEGACYMAXOCCUPANCY`, and `SCHEDULE_ILP`.
- Important types are `TentativeSchedule` and `Region`. A `Region` tracks current MIR bounds and pressure plus an optional detached “best schedule” candidate.
- Key dependencies are `GCNRegPressure` and LLVM machine scheduler infrastructure; the class also stores a `GCNUpwardRPTracker` and saved DAG mutations.
- Important methods correspond to the orchestration responsibilities: region collection (`enterRegion`), end-of-pass dispatch (`finalizeSchedule`), pressure measurement, region sorting, detached schedule capture, occupancy maximization, and schedule application.
- Integration role: the header exposes a scheduler driver that can test multiple backends against the same region and commit only occupancy-safe results.
- Risks/study notes: much of the complexity is in templated range-generic scheduling/pressure functions, so behavior depends on whether the schedule is attached `SUnit*` data or detached `MachineInstr*` order.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNMinRegStrategy.cpp`
- Implements an experimental top-down scheduler aimed at minimizing live-register pressure, exported as `makeMinRegSchedule`.
- State is intentionally small: a ready queue `RQ`, a copied `NumPreds` array for “not yet scheduled” tracking, and per-candidate integer priority.
- Candidate selection is multi-stage: highest explicit priority first, then minimize the number of successors left not-ready, then maximize the number of successors made ready, then fall back to original program order (`NodeNum`).
- `bumpPredsPriority` is the distinctive heuristic: when a scheduled node leaves no ready successors, it propagates priority backward to predecessors of currently blocked successors, pushing the schedule toward completing dependency cones and reducing live ranges.
- `releaseSuccessors` decrements copied predecessor counts and enqueues newly ready nodes. The DAG itself is not mutated as aggressively as in the ILP scheduler.
- Integration role: used by `GCNIterativeScheduler` both as a direct scheduling strategy and as a fallback/best-schedule cache when occupancy needs to be recovered.
- Risks/study notes: readiness computations repeatedly rescan predecessor lists, so the heuristic is simple but potentially expensive on dense DAGs. It does not model latency, hazards, or target-specific special cases directly.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.cpp`
- Implements a post-allocation-style MIR optimization that tries to reassign NSA image instruction address VGPRs from non-contiguous to contiguous physical registers so later shrinking can use sequential encodings.
- `GCNNSAReassignImpl` depends on `VirtRegMap`, `LiveRegMatrix`, and `LiveIntervals`, and is gated by subtarget support for both NSA and non-NSA encodings.
- `CheckNSA` classifies instructions as not NSA, fixed/unmodifiable, contiguous, or non-contiguous. The “fixed” class covers many bailout cases: physregs, wider-than-32-bit tuples, subregs, pre-split regs, copies, missing intervals, or unassigned regs.
- `scavengeRegs`, `canAssign`, and `tryAssignRegisters` form the core relocation mechanism: temporarily unassign current physregs, test interference on candidate contiguous VGPR ranges, and commit if free.
- The main `run` loop gathers candidate instructions, tries to scavenge a contiguous block for each non-contiguous one, and rejects a successful reassignment if it would regress another already-contiguous NSA instruction within the overlapping live range window.
- Integration role: this pass tunes physical allocation after RA analyses exist, using occupancy-derived VGPR limits from `SIMachineFunctionInfo`.
- Risks/study notes: the pass is intentionally conservative and may skip many legal cases. It also works around a known `LiveRegMatrix`/split inconsistency (`#48911`). Both legacy and new-PM wrappers report all analyses preserved even though physreg assignments are changed, so correctness relies on the mutation staying within those analyses’ maintained invariants.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.h`
- Declares the new-pass-manager wrapper `GCNNSAReassignPass`.
- The only public API is `run(MachineFunction &, MachineFunctionAnalysisManager &)`, matching the implementation’s use of `VirtRegMapAnalysis`, `LiveRegMatrixAnalysis`, and `LiveIntervalsAnalysis`.
- Integration role: this is a thin entry point; all substantive policy is in the `.cpp`.
- Study note: because the header is minimal, the implementation must be read alongside pass-pipeline registration elsewhere to understand when reassignment happens relative to shrinking and RA cleanup.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.cpp`
- Implements a pre-RA estimation pass that reserves one SGPR pair if the function likely contains an unconditional branch whose offset may exceed architectural range after later code growth.
- Hidden option `amdgpu-long-branch-factor` scales how aggressively a branch is considered “long”; `0` disables reservation.
- `generateBlockInfo` approximates each basic block’s size as `8 *` the count of non-meta instructions and then computes block offsets by linear accumulation.
- `run` finds an unused `SGPR_64` register pair via `SIRegisterInfo::findUnusedRegister`, scans last non-debug unconditional branches, estimates branch distance from destination block offset, and if out of range calls `SIMachineFunctionInfo::setLongBranchReservedReg`.
- Integration role: this pass creates headroom for later long-branch expansion when real post-RA size is not yet knowable because spills and other expansions have not happened.
- Risks/study notes: the size model is deliberately rough and only examines unconditional tail branches. It uses destination offset rather than exact source-to-destination delta, so it is a heuristic safety margin, not a precise branch-relaxation analysis.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.h`
- Declares the new-pass-manager wrapper `GCNPreRALongBranchRegPass`.
- Public API is only `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Integration role: pipeline hook for the SGPR-reservation heuristic implemented in the `.cpp`.
- Study note: all interesting semantics live in `SIMachineFunctionInfo` and the instruction-info branch-range query, not in this header.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.cpp`
- Implements several pre-RA MIR optimizations: folding split 64-bit SGPR immediate initialization into `S_MOV_B64_IMM_PSEUDO`, improving AGPR copy sources, adding True16 allocation hints, and protecting BVH stack source tuples with implicit uses.
- `processReg` is the main register-local routine. For SGPR64 it looks for exactly two `S_MOV_B32` subreg defs and replaces them with one pseudo-immediate move, updating `LiveIntervals`. For AGPR destinations it can rewrite AGPR-to-AGPR `COPY` to use the original `V_ACCVGPR_WRITE_B32_e64` source and then rebuild affected intervals.
- `hintTrue16Copy` emits register-allocation hints that prefer matching `VGPR_16` values with the `lo16` half of `VGPR_32`, enabling later COPY elimination on subtargets with real True16 instructions.
- `optimizeBVHStack` detects `DS_BVH_STACK_*` instructions fed by BVH image ops, then adds implicit uses of the full source registers to prevent partial reallocation that would force an early BVH wait.
- `run` iterates virtual registers with live intervals, filters to SGPR64 or AGPR classes depending on subtarget generation, applies `processReg`, then scans instructions for COPY/BVH stack follow-up optimizations.
- Integration role: this pass sits before RA so rematerialization and allocator decisions can benefit from the transformed pseudos and hints.
- Risks/study notes: the pattern matching is narrow by design and returns early on many mixed-definition cases. The pass rebuilds live intervals repeatedly and claims all analyses preserved, so its correctness depends on explicit LIS maintenance being complete.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.h`
- Declares the new-pass-manager wrapper `GCNPreRAOptimizationsPass`.
- Exposes only the standard `run(MachineFunction &, MachineFunctionAnalysisManager &)` entry point.
- Integration role: hook for the pre-RA MIR canonicalizations and allocation-hint insertion implemented in the `.cpp`.
- Study note: this header is intentionally thin; the pass’s actual scope is broader than its name suggests because it includes both rematerialization-oriented folding and allocator steering.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNProcessors.td`
- TableGen source defining AMDGPU processor models and CPU-name aliases from `generic` through `gfx1310`.
- The important configuration objects are `ProcessorModel<name, SchedModel, FeatureSet>` entries. These bind frontend CPU names to scheduler models such as `SIQuarterSpeedModel`, `SIDPGFX950FullSpeedModel`, `GFX11SpeedModel`, and `GFX1250SpeedModel`, plus feature bundles like `FeatureISAVersion9_0_A.Features`.
- It includes both exact hardware names (`gfx908`, `gfx90a`, `gfx1200`) and marketing/alias names (`tahiti`, `hawaii`, `polaris10`), plus family-generic aggregations (`gfx9-generic`, `gfx10-3-generic`, `gfx12-5-generic`).
- Integration role: these model bindings drive subtarget feature queries and scheduling model selection elsewhere, including hazard-recognizer behavior that is heavily keyed off `GCNSubtarget`.
- Risks/study notes: generic entries are not meant to model a real single device; comments explicitly call out test-only usefulness for some targets. The `gfx1310` entry currently reuses `GFX12SpeedModel`, which is a visible place to watch for later divergence between ISA version and scheduler model.
