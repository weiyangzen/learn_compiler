## `sources/llvm-project/llvm/lib/CodeGen/MachineInstr.cpp`
- Purpose: core `MachineInstr` implementation. This file owns operand storage/lifetime, use-def list maintenance, memoperand/symbol side data, equality/comparison logic, debug-value helpers, printing/dumping, alias queries, and many small legality/profitability predicates used by other CodeGen passes.
- Important symbols/configuration: `PrintMIAddrs`; constructors and `addImplicitDefUseOperands`; operand mutation (`addOperand`, `removeOperand`, `insert`, `tieOperands`, `findTiedOperandIdx`); extra-info packing via `setExtraInfo`; IR flag import via `copyFlagsFromInstruction`; motion/deadness helpers (`isSafeToMove`, `wouldBeTriviallyDead`, `isDead`); memory queries (`mayAlias`, `hasOrderedMemoryRef`, `isDereferenceableInvariantLoad`); printing path (`print`, `dump`, `dumpr`); spill/debug builders like `buildDbgValueForSpill`.
- Dependencies: heavily coupled to `MachineFunction`, `MachineBasicBlock`, `MachineRegisterInfo`, `MachineMemOperand`, `MCInstrDesc`, `TargetInstrInfo`, `TargetRegisterInfo`, `AliasAnalysis`, debug metadata (`DIExpression`, `DILocalVariable`, `DILabel`), and stackmap/statepoint helpers.
- Integration role: this is the substrate used by nearly every machine-level transform. Passes like LICM, bundling, cleanup, register allocation, and debug-info maintenance rely on these predicates and mutation routines being correct.
- Risks: many routines assume a valid parent/function context; tied-operand bookkeeping is fragile across insert/remove; memoperand cloning/merging is intentionally conservative; physical-register semantics differ sharply from virtual registers; `isSafeToMove` and alias checks are conservative and easy to misuse if a pass assumes stronger guarantees.
- Study notes: follow three clusters first: operand storage/use-lists, memory side-data (`MachineMemOperand`/symbols), and move/deadness legality. Then read printing/debug helpers for how MIR is surfaced and how debug instructions differ from normal defs/uses.

## `sources/llvm-project/llvm/lib/CodeGen/MachineInstrBundle.cpp`
- Purpose: bundle formation and teardown. It can remove synthetic `BUNDLE` headers (`unpackBundles`) and finalize grouped instructions into a single bundle header that summarizes visible defs/uses and memory effects.
- Important symbols/configuration: `unpackBundles`; legacy/new PM pass wrappers; `finalizeBundle` overloads; `finalizeBundles`; register analysis helpers `AnalyzeVirtRegInBundle`, `AnalyzeVirtRegLanesInBundle`, `AnalyzePhysRegInBundle`.
- Dependencies: uses `MIBundleBuilder`, `MachineInstrBuilder`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineFunctionPass`, and PM plumbing. Bundling depends on per-instruction flags such as `BundledPred/BundledSucc`, kill/dead bits, tied operands, and memoperands.
- Integration role: this is the normalization layer between a sequence of bundled instructions and the synthetic `BUNDLE` instruction that later passes can reason about. It also preserves summary defs/uses, frame flags, and merged memrefs on the header.
- Risks: `finalizeBundle` rewrites operand semantics by setting `isInternalRead`, synthesizing implicit defs/uses, and recreating tied constraints; if the underlying instructions have unusual operand ordering or incomplete flags, bundle summaries can misrepresent real dependencies.
- Study notes: focus on how local defs/extern uses are collected and promoted to the bundle header. The distinction between internal reads, dead defs, killed uses, and tied virtual operands is the key semantic payload.

## `sources/llvm-project/llvm/lib/CodeGen/MachineLICM.cpp`
- Purpose: machine-level loop invariant code motion, with separate pre-regalloc and post-regalloc strategies. It hoists safe invariant instructions from loops into preheaders and can CSE hoisted instructions against preheader code.
- Important symbols/configuration: CLI knobs `AvoidSpeculation`, `HoistCheapInsts`, `HoistConstStores`, `HoistConstLoads`, `BlockFrequencyRatioThreshold`, `DisableHoistingToHotterBlocks`; core engine `MachineLICMImpl`; candidate filtering via `IsLICMCandidate`, `IsLoopInvariantInst`, `IsProfitableToHoist`; load unfolding in `ExtractHoistableLoad`; CSE support with `CSEMap`, `LookForDuplicate`, `EliminateCSE`; preheader creation via `getOrCreatePreheader`.
- Dependencies: relies on `MachineLoopInfo`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `AAResults`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetLowering`, `TargetSchedModel`, and `MachineInstr` legality helpers like `isSafeToMove`, `isDereferenceableInvariantLoad`, `mayAlias`.
- Integration role: sits after instruction selection/lowering to hoist machine-specific invariants not exposed at IR level. Pre-RA mode models virtual-register pressure; post-RA mode reasons about physical reg units, spill slots, and live-ins.
- Risks: profitability is heuristic-heavy; speculation and hotness gating can materially change behavior; physical-register safety post-RA is conservative but still subtle; CSE after hoisting requires register-class compatibility and correct duplicate detection; load hoisting depends on memoperands and loop-exit dominance.
- Study notes: read in this order: candidate legality, profitability/reg-pressure model, hoisting mechanics, then CSE/load-unfolding. Compare pre-RA and post-RA paths because they solve different hazards.

## `sources/llvm-project/llvm/lib/CodeGen/MachineLateInstrsCleanup.cpp`
- Purpose: late pass that removes redundant simple instructions defining the same physical register with identical semantics, mainly immediate loads and frame-address anchor computations after frame-index elimination.
- Important symbols/configuration: `MachineLateInstrsCleanup`; `Reg2MIMap` and `RegKills`; `isCandidate`; `processBlock`; `removeRedundantDef`; `clearKillsForDef`; `NumRemoved` statistic.
- Dependencies: depends on `MachineInstr::isIdenticalTo`, `isSafeToMove`, register modification queries, CFG traversal in reverse post-order, and target frame register info from `TargetRegisterInfo`.
- Integration role: a local cleanup pass after register allocation (`NoVRegs` required) that opportunistically reuses already-available physical register values across predecessor-equivalent blocks and within a block.
- Risks: only handles narrow instruction shapes; correctness depends on conservative candidate filtering and kill-flag repair across predecessor chains; any hidden side effects or unmodeled operands would make reuse unsafe, so the pass intentionally rejects many instructions.
- Study notes: the important idea is not general CSE, but “same reg, same instruction, still live.” Track how predecessor agreement seeds reusable defs and how kill flags are cleared when the later redundant def is removed.

## `sources/llvm-project/llvm/lib/CodeGen/MachineLoopInfo.cpp`
- Purpose: machine-level loop analysis wrapper plus `MachineLoop` utilities. It instantiates generic loop analysis for `MachineBasicBlock` and exposes loop-structure, preheader, metadata, and invariance helpers used by machine passes.
- Important symbols/configuration: `MachineLoopAnalysis`, `MachineLoopInfoWrapperPass`, `MachineLoopInfo::calculate/invalidate`; `MachineLoop::getTopBlock`, `getBottomBlock`, `findLoopControlBlock`, `getStartLoc`, `getLoopID`, `isLoopInvariantImplicitPhysReg`, `isLoopInvariant`; `MachineLoopInfo::findLoopPreheader`.
- Dependencies: built on `MachineDominatorTree` and generic `LoopInfoBase`; invariance queries depend on `MachineRegisterInfo`, `TargetRegisterInfo`, and `TargetInstrInfo`.
- Integration role: foundational analysis for passes like `MachineLICM`. It translates CFG dominance into machine-loop structure and exposes machine-aware invariance rules, especially around physical registers and live-ins.
- Risks: loop invariance at machine level is stricter than IR-level intuition because physical registers, dead defs, and allocatable ambient registers matter; speculative preheader discovery is heuristic and may reject multi-loop-sharing candidates.
- Study notes: `isLoopInvariant` is the most useful routine here. It explains why machine LICM cannot treat physical-register uses/defs naively and why live-in/clobber state matters.

## `sources/llvm-project/llvm/lib/CodeGen/MachineLoopUtils.cpp`
- Purpose: loop transformation helper for peeling a single-block loop either from the front or back by cloning the block and rewiring SSA/CFG edges.
- Important symbols/configuration: internal `findEquivalentInstruction`; exported `PeelSingleBlockLoop`; direction enum use via `LPD_Front`/`LPD_Back`.
- Dependencies: uses `MachineFunction`, `MachineBasicBlock`, `MachineRegisterInfo`, and `TargetInstrInfo`. It clones instructions with `CloneMachineInstr`, creates new virtual registers, rewrites PHIs, and rebuilds branches with target hooks.
- Integration role: utility for machine loop transforms needing structural peeling after lowering, when both CFG and MIR SSA-like virtual-register relationships must be preserved.
- Risks: assumes a very specific loop shape (single block, identifiable preheader/exit, analyzable branches); PHI handling is positional and tailored to two incoming values; physical registers are not remapped, so semantics rely on cloned code being valid as-is.
- Study notes: follow the dataflow remap first, then PHI surgery, then CFG rewiring. The front-peel vs back-peel cases differ mainly in who keeps the initial value versus the loop-carried value.

## `sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfo.cpp`
- Purpose: owns module-wide machine-codegen state, especially the mapping from IR `Function` to `MachineFunction`, target-specific machine module info, and backend diagnostic plumbing.
- Important symbols/configuration: `MachineModuleInfo::initialize/finalize`; constructors and move constructor; `getMachineFunction`, `getOrCreateMachineFunction`, `deleteMachineFunctionFor`, `insertFunction`; `FreeMachineFunction` pass; `MachineModuleInfoWrapperPass`; inline-asm diagnostic cookie extraction via `getLocCookie`.
- Dependencies: tied to `TargetMachine`, `MCContext`, `MachineFunction`, `TargetSubtargetInfo`, and LLVM diagnostic APIs (`DiagnosticInfoSrcMgr`). It also invokes target callbacks like `registerMachineRegisterInfoCallback`.
- Integration role: central allocator/lifecycle manager for `MachineFunction` objects during backend execution. Also wires backend/inline-asm source diagnostics back into `LLVMContext`.
- Risks: lifetime management is crucial; stale `LastRequest/LastResult` caches are reset on deletion but any external raw pointer retention would be unsafe. Diagnostic location cookies depend on metadata layout conventions from inline asm lowering.
- Study notes: read `getOrCreateMachineFunction` carefully; it shows when target-specific `MachineFunction` state is initialized and when MRI callbacks fire. The wrapper/analysis split matters for legacy vs new pass managers.

## `sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfoImpls.cpp`
- Purpose: object-format-specific `MachineModuleInfoImpl` support plus common stub-sorting helpers.
- Important symbols/configuration: anchor methods for `MachineModuleInfoMachO/ELF/COFF/Wasm`; `MachineModuleInfoImpl::getSortedStubs`; `getSortedExprStubs`; `MachineModuleInfoELF` constructor reading `"ptrauth-sign-personality"` module flag into `HasSignedPersonality`.
- Dependencies: uses `DenseMap`, `MCSymbol`, `MCExpr`, module flags, and `array_pod_sort`.
- Integration role: provides deterministic symbol/expr stub ordering for object emission and lets per-format MMI implementations carry extra state, here including an ELF pointer-authentication-related flag.
- Risks: behavior is intentionally thin; the main subtlety is that sorting clears the backing maps, so callers must treat the returned lists as the transferred state.
- Study notes: this file is small but important for emission determinism and format-specific policy. The ELF constructor shows one concrete way backend module flags feed object-file behavior.

## `sources/llvm-project/llvm/lib/CodeGen/MachineModuleSlotTracker.cpp`
- Purpose: extends `ModuleSlotTracker` so backend-created metadata referenced only from machine-level structures can receive slot numbers for printing/serialization.
- Important symbols/configuration: `processMachineFunctionMetadata`; `processMachineModule`; `processMachineFunction`; `collectMachineMDNodes`; constructor wiring custom process hooks; `MDNStartSlot/MDNEndSlot` range tracking.
- Dependencies: depends on `MachineFunction`, `MachineInstr`, `MachineMemOperand`, `AAMDNodes`, and base `ModuleSlotTracker`/`AbstractSlotTrackerStorage`.
- Integration role: used when MIR printing needs stable metadata slot names for AA metadata that did not originate solely from IR textually visible metadata traversal.
- Risks: only memoperand AA metadata is scanned here; if backend code starts attaching other machine-only metadata kinds and expects slot tracking, this logic would need expansion.
- Study notes: the key concept is “augment normal module/function slot tracking with machine-only metadata discovered from memoperands.” This is mainly a MIR/debugging infrastructure file, not a transform.
