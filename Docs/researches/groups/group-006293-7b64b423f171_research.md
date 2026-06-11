## `sources/llvm-project/llvm/lib/CodeGen/MachinePipeliner.cpp`
Purpose: implements LLVM’s machine-level software pipeliner pass using Swing Modulo Scheduling (SMS), with optional fallback `WindowScheduler`. It runs on single-block machine loops before register allocation, while MIR is still in SSA.

Important symbols/configuration:
- `MachinePipeliner::runOnMachineFunction`, `scheduleLoop`, `canPipelineLoop`, `swingModuloScheduler`, `runWindowScheduler` are the main pass entry and loop-selection flow.
- Many `cl::opt` flags gate behavior and tuning: `enable-pipeliner`, `pipeliner-max-mii`, `pipeliner-force-ii`, `pipeliner-max-stages`, `pipeliner-register-pressure`, `window-sched`, `pipeliner-max-num-stores`, testing/experimental codegen toggles, etc.
- `SwingSchedulerDAG::schedule` is the core SMS pipeline: build DAG, add loop-carried deps, compute circuits/MII, order nodes, search for a schedule, then expand to kernel/prolog/epilog code.
- `LoopCarriedOrderDepsTracker`, `SUnitWithMemInfo`, `SwingSchedulerDDG`, `SMSchedule`, `ResourceManager`, and `HighRegisterPressureDetector` are the main internal subsystems.

Dependencies:
- Heavy reliance on LLVM CodeGen analyses and target hooks: `AAResults`, `MachineLoopInfo`, `MachineDominatorTree`, `LiveIntervals`, `MachineOptimizationRemarkEmitter`, `TargetInstrInfo`, `TargetRegisterInfo`, DFA packetizer/sched model.
- Target-specific hooks are essential for loop analysis, memory offset extraction, post-increment modeling, resource modeling, and final schedule acceptance/expansion.

Integration role:
- Bridges generic machine scheduling infrastructure (`ScheduleDAGInstrs`, `SUnit`, dependence edges, resource models) with target loop-pipelining hooks.
- Produces a `ModuloSchedule` then expands it through `ModuloScheduleExpander`, `PeelingModuloScheduleExpander`, or MVE-specific expander.
- Emits optimization remarks and statistics for both successes and rejection reasons.

Risks:
- Correctness depends on subtle dependence modeling. Several comments note preserved legacy behavior, validation-only edges, and FIXME areas around anti/output deps, memory deps, physical register handling, and artificial deps.
- Many heuristics can reject schedules for profitability or safety, so behavior is sensitive to target hooks and command-line flags.
- Register-pressure estimation is approximate and stage-sensitive; schedule normalization for non-pipelined instructions can fail on artificial dependencies.
- There is broad complexity in PHI handling, loop-carried memory aliasing, and instruction rewriting (`InstrChanges` / cloned MIs), which are likely maintenance hotspots.

Study notes:
- Read in this order: loop admission (`canPipelineLoop`) -> DAG/schedule pipeline (`SwingSchedulerDAG::schedule`) -> schedule search (`schedulePipeline`) -> code expansion path.
- Pay attention to the split between ordinary DAG edges, loop-carried edges, and validation-only edges in `SwingSchedulerDDG`.
- The most instructive algorithms here are PHI-cycle rejection, loop-carried memory dependence discovery, recurrence/MII computation, node ordering, and schedule finalization/rewrite.

## `sources/llvm-project/llvm/lib/CodeGen/MachinePostDominators.cpp`
Purpose: provides machine-function post-dominator tree analysis and wrapper pass plumbing.

Important symbols/configuration:
- Explicit template instantiations for `DominatorTreeBase<MachineBasicBlock, true>` and `DomTreeBuilder::{Calculate,InsertEdge,DeleteEdge,ApplyUpdates,Verify}` define the machine postdom implementation boundary.
- `MachinePostDominatorTreeAnalysis::run` is the new pass manager entry.
- `MachinePostDominatorTreeWrapperPass` is the legacy pass-manager wrapper; `runOnMachineFunction` just recalculates and preserves all.
- `MachinePostDominatorTree::findNearestCommonDominator` handles multiple blocks and returns `nullptr` when the virtual root is reached.

Dependencies:
- Uses generic dominator-tree construction from `GenericDomTreeConstruction.h`.
- Depends on global verification toggle `VerifyMachineDomInfo`.

Integration role:
- Supplies postdom information to other machine analyses/passes, including region formation in `MachineRegionInfo.cpp`.
- Supports both new PM analysis queries and old PM wrapper usage.

Risks:
- Minimal local logic; correctness mostly depends on generic domtree code and CFG validity.
- `findNearestCommonDominator` returning `nullptr` at the virtual root is important for callers to handle explicitly.

Study notes:
- This file is mostly pass/analysis wiring rather than algorithmic code.
- The key distinction from machine dominators is the `true` template parameter for postdom mode and the virtual-root behavior.

## `sources/llvm-project/llvm/lib/CodeGen/MachineRegionInfo.cpp`
Purpose: computes machine-level single-entry/single-exit regions over `MachineFunction` CFGs.

Important symbols/configuration:
- Explicit template instantiations for `RegionBase`, `RegionNodeBase`, and `RegionInfoBase` over `RegionTraits<MachineFunction>`.
- `MachineRegionInfo::recalculate` sets `DT`, `PDT`, `DF`, creates a top-level region rooted at CFG entry, then calls inherited region calculation.
- `MachineRegionInfoPass::runOnMachineFunction` obtains `MachineDominatorTree`, `MachinePostDominatorTree`, and `MachineDominanceFrontier`, then rebuilds region info.
- Statistics: `numMachineRegions`, `numMachineSimpleRegions`; verification gated by `MachineRegionInfo::VerifyRegionInfo`.

Dependencies:
- Depends on `MachinePostDominators`, dominator tree, and machine dominance frontier.
- Uses shared region-analysis infrastructure from `RegionInfoImpl.h`.

Integration role:
- Adapts generic region analysis to machine CFGs and exposes it as a machine pass.
- Likely consumed by later analyses/optimizations that want SESE region structure below IR level.

Risks:
- Region quality and verification depend on the correctness of all three prerequisite CFG analyses.
- `updateStatistics` notes its `isSimple()` check is slow; stats gathering can be nontrivial overhead when enabled.

Study notes:
- Most behavior is inherited from generic region infrastructure; this file mainly binds machine-specific types and pass dependencies.
- The top-level region is explicitly constructed as `(Entry, nullptr)`, which is the root of subsequent region discovery.

## `sources/llvm-project/llvm/lib/CodeGen/MachineRegisterInfo.cpp`
Purpose: implements `MachineRegisterInfo`, the central MIR register database for virtual/physical register metadata, use-def chains, live-ins, CSR handling, and register-class/type constraints.

Important symbols/configuration:
- Constructor initializes subregister liveness based on CLI override `enable-subreg-liveness` or target default.
- Virtual register lifecycle: `createIncompleteVirtualRegister`, `createVirtualRegister`, `createGenericVirtualRegister`, `cloneVirtualRegister`, `clearVirtRegs`, `clearVirtRegTypes`.
- Constraint APIs: `setRegClass`, `setRegBank`, `constrainRegClass`, `constrainRegAttrs`, `recomputeRegClass`, `setType`.
- Use-def chain maintenance: `addRegOperandToUseList`, `removeRegOperandFromUseList`, `moveOperands`, `verifyUseList(s)`.
- Query/update helpers: `getVRegDef`, `getUniqueVRegDef`, non-debug single-use helpers, `replaceRegWith`, `clearKillFlags`, live-in queries and `EmitLiveInCopies`.
- Physical-register/CSR logic: `freezeReservedRegs`, `isConstantPhysReg`, `isPhysRegModified`, `isPhysRegUsed`, `disableCalleeSavedRegister`, `getCalleeSavedRegs`, `setCalleeSavedRegs`, `isReservedRegUnit`.

Dependencies:
- Relies on `TargetRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, `MachineInstr`, `MachineOperand`, and MIR invariants like SSA in some queries.
- Uses IR attributes for noreturn/unwind logic in `isNoReturnDef`.

Integration role:
- Core shared state used by almost every machine pass; many other files in this work item query `getVRegDef`, register classes, pressure sets, live-ins, and reserved regs.
- Mediates between generic MIR mutation and target-specific register constraints.

Risks:
- Use-def list integrity is critical; low-level methods manipulate intrusive operand chains directly.
- Some APIs assume SSA or unique defs (`getVRegDef`, `getUniqueVRegDef`); misuse outside those conditions can assert or misbehave.
- Physical register state has nuanced exceptions (`noreturn`/`nounwind`, reserved-by-user CSRs, alias checks), so callers need precise expectations.
- Mixed register-class/register-bank/type constraints can fail or silently narrow options.

Study notes:
- The file is best understood in layers: vreg creation/attrs, intrusive use-list maintenance, query helpers, then physreg/live-in/CSR management.
- `moveOperands` is especially important for understanding how operand storage relocation preserves register use-def chains.

## `sources/llvm-project/llvm/lib/CodeGen/MachineSSAContext.cpp`
Purpose: specializes the generic SSA-context abstraction for Machine IR so generic SSA utilities can operate on `MachineFunction`/`MachineInstr`/`Register`.

Important symbols/configuration:
- `appendBlockDefs` collects all defs from a machine block.
- `appendBlockTerms` has const and non-const overloads using `block.terminators()`.
- `getDefBlock` maps a register to its defining block via `getVRegDef`.
- `isConstantOrUndefValuePhi` handles both normal `PHI` and GlobalISel `G_PHI`; for `G_PHI` it treats `IMPLICIT_DEF`/`G_IMPLICIT_DEF` as undef.
- `getIntrinsicID` extracts IDs from `GIntrinsic`.
- `print` / `printAsOperand` provide MIR-aware pretty-printers for blocks, instructions, and registers.

Dependencies:
- Depends on `MachineRegisterInfo`, `GenericMachineInstrs.h`, and target opcodes for `G_IMPLICIT_DEF` / `IMPLICIT_DEF`.
- Assumes MIR SSA semantics for `getVRegDef` queries.

Integration role:
- Adapter layer for generic SSA algorithms and diagnostics over machine IR.
- Particularly relevant for utilities that need block defs, terminators, PHI semantics, and value printing without hardcoding MIR details.

Risks:
- `getDefBlock` assumes a definitional instruction exists for nonzero registers.
- `isConstantOrUndefValuePhi` has different logic for `PHI` vs `G_PHI`; callers should not assume uniform behavior across MIR dialects.

Study notes:
- This file is intentionally thin; its value is in clarifying what generic SSA machinery considers the MIR equivalents of defs, terminators, undef, intrinsic, and pretty-printing.

## `sources/llvm-project/llvm/lib/CodeGen/MachineSSAUpdater.cpp`
Purpose: implements machine-level SSA repair/update utilities for rewriting values across unstructured CFG changes, analogous to IR `SSAUpdater`.

Important symbols/configuration:
- `MachineSSAUpdater::Initialize`, `HasValueForBlock`, `AddAvailableValue` manage the per-block available-value map.
- `GetValueAtEndOfBlock`, `GetValueInMiddleOfBlock`, `RewriteUse` are the main client-facing APIs.
- `LookForIdenticalPHI` reuses equivalent existing PHIs instead of inserting duplicates.
- `InsertNewDef` is the helper for creating `PHI`, `COPY`, or `IMPLICIT_DEF` definitions with cloned vreg attrs.
- The `SSAUpdaterTraits<MachineSSAUpdater>` specialization plugs MIR blocks/values/PHIs into generic `SSAUpdaterImpl`.

Dependencies:
- Uses `MachineRegisterInfo`, `MachineInstrBuilder`, target opcodes, and target register-class constraints.
- Delegates placement/search logic to `SSAUpdaterImpl` from `llvm/Transforms/Utils/SSAUpdaterImpl.h`.

Integration role:
- Lets machine passes rewrite register uses after CFG/value transformations while reestablishing SSA form.
- Handles MIR-specific cases: PHI operands are `(reg, mbb)` pairs, values are `Register`, poison/undef is modeled with `IMPLICIT_DEF`, and register-class mismatches may require inserted `COPY`s.

Risks:
- `GetValueInMiddleOfBlock` has the subtle “definition later in the same block” case; that is the main correctness-sensitive path.
- `RewriteUse` may insert copies when class constraints cannot be reconciled; this preserves correctness but can affect code quality.
- Existing-value-only mode returns `$noreg`/empty `Register` instead of materializing defs, so callers must tolerate failure.

Study notes:
- Read `GetValueInMiddleOfBlock` first; it explains why machine SSA repair needs more than “value at block end”.
- The traits specialization is the key bridge to generic SSAUpdater logic; it defines how PHIs, predecessors, poison, and values behave in MIR.
