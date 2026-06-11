## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervals.cpp`
- Purpose: core machine-function liveness analysis for register allocation. It builds virtual-register intervals, physical register-unit ranges, and regmask interference data, and exposes both new-pass-manager and legacy pass entry points.
- Important symbols/configuration: `LiveIntervalsAnalysis::run`, `LiveIntervalsWrapperPass::runOnMachineFunction`, `LiveIntervals::analyze`, `computeVirtRegs`, `computeRegMasks`, `computeLiveInRegUnits`, `shrinkToUses`, `computeDeadValues`, `handleMove`, `repairIntervalsInRange`, `splitSeparateComponents`, `constructMainRangeFromSubranges`. Hidden flags: `precompute-phys-liveness` and `use-segment-set-for-physregs`.
- Dependencies: tightly coupled to `SlotIndexes`, `MachineDominatorTree`, `MachineRegisterInfo`, `TargetRegisterInfo`, `LiveIntervalCalc`, `VirtRegMap`, and statepoint/regmask machinery. Many routines assume `LICalc`, slot indexes, and dominance are current.
- Integration role: central substrate for linear-scan/regalloc-style passes. It supports interval construction, mutation after instruction motion/bundling, regmask queries, spill-weight helpers, and post-allocation kill/dead flag rebuilding.
- Risks: this file mutates both interval structures and MI flags; correctness depends on subtle slot semantics (`reg`, `dead`, `early-clobber`, block slots), exact PHI handling, and subregister lane tracking. `HMEditor` move logic is especially fragile because it incrementally rewrites segments in-place.
- Study notes: start with `analyze`, then `computeVirtRegInterval`/`computeRegUnitRange`, then the shrink path (`shrinkToUses` + `extendSegmentsToUses` + `computeDeadValues`), then the update path (`handleMove`, `repairIntervalsInRange`). The file is effectively the mutating API for interval-maintaining passes.

## `sources/llvm-project/llvm/lib/CodeGen/LivePhysRegs.cpp`
- Purpose: utility for tracking liveness of physical registers while walking machine instructions forward or backward.
- Important symbols/configuration: `removeDefs`, `addUses`, `stepBackward`, `stepForward`, `available`, `addBlockLiveIns`, `addBlockLiveOuts`, `addPristines`, `recomputeLivenessFlags`, `computeLiveIns`, `addLiveIns`, `isPhysRegUsedAfter`.
- Dependencies: uses `MachineInstrBundle` operand iteration, `MachineFrameInfo` callee-saved metadata, `MachineBasicBlock` livein/liveout lists, and `TargetRegisterInfo` aliasing/subregister knowledge.
- Integration role: lightweight alternative to full live-interval analysis for local/block-level reasoning, especially for recomputing physical kill/dead flags and deriving live-ins/live-outs around block boundaries.
- Risks: `stepForward` explicitly depends on accurate existing kill flags and is marked “not recommended”; correctness around dead defs, regmasks, and pristine/callee-saved treatment is target-sensitive.
- Study notes: compare `stepBackward` vs `stepForward`; backward stepping is the canonical model. `recomputeLivenessFlags` shows the intended end-to-end usage pattern.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeCalc.cpp`
- Purpose: lower-level engine that extends a `LiveRange` to uses, discovers reaching defs, inserts PHI-like value numbers, and updates SSA form for live intervals/ranges.
- Important symbols/configuration: `reset`, `extend`, `findReachingDefs`, `calculateValues`, `updateSSA`, `updateFromLiveIns`, `isDefOnEntry`, `isJointlyDominated`. `UndefVNI` is a sentinel representing undef reachability.
- Dependencies: requires `MachineFunction`, `SlotIndexes`, `MachineDominatorTree`, `MachineRegisterInfo`, and `LiveRangeUpdater`. Operates on `VNInfo` allocator and CFG predecessor structure.
- Integration role: algorithmic backend used by higher-level interval construction/editing code such as `LiveIntervals` and split/edit workflows. It converts sparse use/def facts into SSA-consistent live segments.
- Risks: heavy reliance on precise CFG + dominance + slot-index invariants. Sentinel `UndefVNI` and mixed defined/undef propagation make the multi-predecessor path subtle; debug builds explicitly fatal on invalid global physreg cases.
- Study notes: the key control split is “single unique reaching value” vs “multiple/undef-reaching values”. Read `findReachingDefs` first, then `updateSSA`, then `updateFromLiveIns`.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeEdit.cpp`
- Purpose: edit helper for splitting/spilling/rematerializing virtual live ranges and cleaning up dead code after edits.
- Important symbols/configuration: `createEmptyIntervalFrom`, `createFrom`, `canRematerializeAt`, `rematerializeAt`, `foldAsLoad`, `eliminateDeadDef`, `eliminateDeadDefs`, `calculateRegClassAndHint`. Statistics track DCE, folded loads, fractured ranges, rematerializations.
- Dependencies: depends on `LiveIntervals`, `VirtRegMap`, `MachineRegisterInfo`, `TargetInstrInfo`, and spill-weight/regclass recomputation helpers.
- Integration role: this is the imperative “surgery” layer used by register allocators and splitters after deciding to spill/split/rematerialize. It coordinates interval edits with instruction deletion/folding and VRM ancestry bookkeeping.
- Risks: mixes semantic transforms with liveness maintenance. The rematerialization preservation path intentionally keeps some dead defs alive via `DeadRemats`, and physreg-reading dead defs are degraded to `KILL` instead of erased, which is easy to misread.
- Study notes: `eliminateDeadDef` is the densest function; it encodes many edge cases for original regs, remat preservation, physreg reads, and subranges. `foldAsLoad` is a good example of instruction replacement plus interval repair.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeShrink.cpp`
- Purpose: local machine-function pass that hoists certain instructions within a basic block to reduce operand live ranges.
- Important symbols/configuration: `LiveRangeShrink::runOnMachineFunction`, `BuildInstOrderMap`, `FindDominatedInstruction`, `isCodeMotionBarrier`. Statistic: `NumInstrsHoistedToShrinkLiveRange`.
- Dependencies: uses `MachineRegisterInfo` one-use/one-def queries, `TargetInstrInfo::isCopyInstr`, and local block traversal only; it does not consult global liveness analyses.
- Integration role: a late/local heuristic cleanup pass that can reduce pressure before or around register allocation by bringing defs closer to consumers.
- Risks: deliberately conservative but still schedule-sensitive. The heuristic only supports one-def instructions, multiple specific use properties, same register-class matching, and barrier/order tracking; subtle motion bugs would show up as changed semantics within the block.
- Study notes: the important abstraction is `IOM` (“dominating order” inside the suffix of a block). The pass is local and heuristic, not a general scheduler.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeUtils.h`
- Purpose: header-only helper for redistributing segments and value numbers from one live range into split ranges.
- Important symbols/configuration: template `DistributeRange`.
- Dependencies: generic over `LiveRangeT` and equivalence-class mapping; directly manipulates `segments`, `valnos`, and `VNInfo::id`.
- Integration role: low-level utility used by split workflows after some external classifier decides which value numbers belong to which component/range.
- Risks: assumes destination ranges are empty/non-overlapping and mutates `VNInfo` ownership/IDs in place. Callers must provide a correct `VNIClasses` partition.
- Study notes: this is a pure structural move/renumber routine; it does not validate semantic liveness.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRegMatrix.cpp`
- Purpose: live-register interference matrix used by register allocators to test whether a virtual interval can be assigned to a physical register.
- Important symbols/configuration: legacy/new PM wrappers, `init`, `assign`, `unassign`, `checkRegMaskInterference`, `checkRegUnitInterference`, `checkInterference`, `checkInterferenceLanes`, `query`, `getOneVReg`, debug `isValid`. Statistics: `NumAssigned`, `NumUnassigned`.
- Dependencies: `LiveIntervals`, `VirtRegMap`, `LiveIntervalUnion`, `TargetRegisterInfo`, `RegisterCoalescer`’s `CoalescerPair`, lane-mask/regunit iteration.
- Integration role: main fast interference oracle for allocators. It combines three checks: regmask clobbers, fixed physical-unit interference, and virtual-vs-virtual union overlap.
- Risks: caching is subtle. The comments explicitly call out query identity hazards for stack-allocated temporary `LiveRange`s; bypassing the cache in some overloads is a correctness workaround.
- Study notes: `foreachUnit` is the key abstraction: whole-range vs subrange/lane-aware handling is centralized there. `checkInterference` shows the intended check ordering.

## `sources/llvm-project/llvm/lib/CodeGen/LiveRegUnits.cpp`
- Purpose: bitvector-based live physical register-unit set, similar in spirit to `LivePhysRegs` but tracking regunits rather than register numbers.
- Important symbols/configuration: `removeRegsNotPreserved`, `addRegsInMask`, `stepBackward`, `accumulate`, `addPristines`, `addLiveOuts`, `addLiveIns`.
- Dependencies: `TargetRegisterInfo` regunit/root iteration, `MachineOperand` regmask queries, `MachineFrameInfo` callee-saved data, and block livein/liveout masks.
- Integration role: cheap physical-liveness utility for analyses or transforms that care about register-unit precision and regmask accumulation rather than interval objects.
- Risks: both mask helpers scan all regunits and their roots, so correctness is straightforward but potentially expensive. Pristine/callee-saved logic mirrors `LivePhysRegs`; target metadata quality matters.
- Study notes: contrast `stepBackward` with `accumulate`: one simulates backward dataflow, the other unions all touched/clobbered units.

## `sources/llvm-project/llvm/lib/CodeGen/LiveStacks.cpp`
- Purpose: analysis container for live intervals of stack slots rather than registers.
- Important symbols/configuration: `LiveStacks::init`, `releaseMemory`, `getOrCreateInterval`, legacy/new PM wrappers, `print`.
- Dependencies: `SlotIndexes` pass registration is preserved/required in the legacy wrapper, but this implementation itself currently does not compute stack-slot liveness; it mostly stores intervals and associated register classes.
- Integration role: bookkeeping object used by register allocators/spillers that populate stack-slot intervals elsewhere.
- Risks: comments explicitly say “No analysis is being done right now.” Consumers must not assume this pass computes intervals automatically.
- Study notes: the main active behavior is `getOrCreateInterval`, which merges register-class info via `TRI->getCommonSubClass`.

## `sources/llvm-project/llvm/lib/CodeGen/LiveVariables.cpp`
- Purpose: sparse machine-code live-variable analysis computing dead defs and killed uses for virtual regs and allocatable physical regs.
- Important symbols/configuration: new/legacy pass wrappers, `analyze`, `runOnBlock`, `runOnInstr`, `HandleVirtRegUse/Def`, `HandlePhysRegUse/Def/Kill`, `HandleRegMask`, `recomputeForSingleDefVirtReg`, `replaceKillInstruction`, `removeVirtualRegistersKilled`, `addNewBlock`, `isLiveOut`. `VarInfo` stores `AliveBlocks` and `Kills`.
- Dependencies: `MachineRegisterInfo`, SSA property for virtual regs, CFG depth-first traversal, target subregister/superregister relations, and unreachable-block elimination as a required legacy dependency.
- Integration role: older/lighter liveness analysis used for dead/kill flags and some local/global virtual-register facts. `LiveIntervals` still preserves/mentions it, though comments say that dependency should eventually disappear.
- Risks: mixed treatment of virtual and physical regs makes the implementation intricate. Physical-reg logic relies on block-local assumptions plus ad hoc handling of partial defs/uses, regmasks, and reserved regs. The file fatals if MIR is not SSA.
- Study notes: split the file mentally into two algorithms: sparse SSA propagation for vregs, and per-block local tracking tables (`PhysRegDef`, `PhysRegUse`, `DistanceMap`) for physregs.

## `sources/llvm-project/llvm/lib/CodeGen/LocalStackSlotAllocation.cpp`
- Purpose: pre-assign local frame indices into a contiguous local stack area and optionally create virtual base registers for frame references that may go out of immediate range.
- Important symbols/configuration: `LocalStackSlotImpl::runOnMachineFunction`, `calculateFrameObjectOffsets`, `AdjustStackOffset`, `AssignProtectedObjSet`, `insertFrameReferenceRegisters`, `lookupCandidateBaseReg`. Statistics: allocations, base registers, replacements.
- Dependencies: `MachineFrameInfo`, `TargetFrameLowering`, `TargetRegisterInfo`, frame-index operand inspection, target hooks `requiresVirtualBaseRegisters`, `needsFrameBaseReg`, `getFrameIndexInstrOffset`, `materializeFrameBaseRegister`, `resolveFrameIndex`.
- Integration role: frame-layout prepass that shapes local object offsets before PEI and reduces later out-of-range addressing problems by seeding reusable virtual base registers.
- Risks: offset math is target-direction-sensitive (`StackGrowsDown`), stack protector placement is special-cased, and base-register reuse is purely local/linear over sorted references. Only first FI operand per instruction is considered for collection.
- Study notes: understand it as two phases: lay out objects into `LocalOffsets`, then rewrite FI references opportunistically. The pass intentionally leaves stack-protector FIs untouched for PEI.

## `sources/llvm-project/llvm/lib/CodeGen/LoopTraversal.cpp`
- Purpose: compute an “optimal” traversal order of machine basic blocks for loop-related processing, based on reverse postorder plus completion tracking of incoming predecessors.
- Important symbols/configuration: `LoopTraversal::traverse`, `isBlockDone`, `MBBInfos`, `TraversedMBBInfo`.
- Dependencies: only `MachineFunction` CFG structure and `ReversePostOrderTraversal`.
- Integration role: utility that emits an ordered list of `(block, primary, done)` traversal records, presumably for passes that want predecessor-completion-aware scheduling over loop CFGs.
- Risks: correctness relies on block numbering and predecessor counts. Dead predecessors are handled by a second cleanup pass over RPO, so clients should expect some blocks to appear as non-primary finalized entries.
- Study notes: the meaning of “done” is encoded entirely by `PrimaryCompleted`, `IncomingCompleted`, `PrimaryIncoming`, and `IncomingProcessed`; the data structure is more important than the algorithmic surface.

## `sources/llvm-project/llvm/lib/CodeGen/LowLevelTypeUtils.cpp`
- Purpose: conversion helpers between LLVM IR `Type`, GlobalISel `LLT`, SelectionDAG `MVT`, approximate `EVT`, and floating-point semantics.
- Important symbols/configuration: `getLLTForType`, `getMVTForLLT`, `getApproximateEVTForLLT`, `getLLTForMVT`, `getFltSemanticForLLT`. Behavior depends on `LLT::getUseExtended()`.
- Dependencies: `DataLayout`, `VectorType`, `PointerType`, `APFloat`, `MVT/EVT`, and LLVM type IDs.
- Integration role: bridges type systems used by IR lowering and codegen backends, especially GlobalISel/SelectionDAG interop.
- Risks: `getApproximateEVTForLLT` intentionally maps non-vector LLTs to integer EVTs only, so it is approximate by design. `getLLTForType` returns empty `LLT()` for unsupported/unsized cases.
- Study notes: the file is mostly policy decisions for representation choice, not complex control flow. The float-specific branches matter if `LLT` extended typing is enabled.

## `sources/llvm-project/llvm/lib/CodeGen/LowerEmuTLS.cpp`
- Purpose: module pass that lowers defined TLS globals into libgcc-style emulated TLS metadata globals `__emutls_v.*` and optionally template globals `__emutls_t.*`.
- Important symbols/configuration: `LowerEmuTLSPass::run`, legacy `LowerEmuTLS::runOnModule`, `addEmuTlsVar`, `copyLinkageVisibility`. Legacy path gates on `TargetMachine::useEmulatedTLS()`.
- Dependencies: `Module`, `GlobalVariable`, `DataLayout`, `TargetPassConfig`, `TargetMachine`, and analysis invalidation of `GlobalsAA`, `ModuleSummaryIndexAnalysis`, `StackSafetyGlobalAnalysis`.
- Integration role: target-specific lowering for backends/runtime models that do not use native TLS access sequences.
- Risks: only defined TLS vars get concrete initializer structures; declarations only get the `__emutls_v.*` symbol shape. Zero-initializer detection suppresses template emission. Linkage/comdat propagation must stay in sync with original globals.
- Study notes: the emitted `__emutls_v.*` layout is explicit in the code: size, alignment, runtime pointer, template pointer.

## `sources/llvm-project/llvm/lib/CodeGen/MBFIWrapper.cpp`
- Purpose: thin wrapper around `MachineBlockFrequencyInfo` that can override frequencies/profile counts for merged or newly created blocks.
- Important symbols/configuration: `getBlockFreq`, `setBlockFreq`, `getBlockProfileCount`, `getEntryFreq`, `view`, internal `MergedBBFreq` map.
- Dependencies: `MachineBlockFrequencyInfo`, `BlockFrequency`, `std::optional`.
- Integration role: preserves a consistent interface while allowing transforms like tail duplication / block placement to consult adjusted frequencies without mutating the underlying MBFI.
- Risks: profile counts are recomputed from modified frequency only when the block exists in `MergedBBFreq`; clients need to remember overrides are partial.
- Study notes: very small file; the main design point is override-on-read rather than eager synchronization back into MBFI.

## `sources/llvm-project/llvm/lib/CodeGen/MIR2Vec.cpp`
- Purpose: implements MIR2Vec vocabulary handling and symbolic MIR embedding generation, plus printer/analysis passes.
- Important symbols/configuration: command-line options `mir2vec-vocab-path`, `mir2vec-opc-weight`, `mir2vec-common-operand-weight`, `mir2vec-reg-operand-weight`, `mir2vec-kind`, `mir2vec-print-all-vocab-entries`. Core classes/functions: `MIRVocabulary`, `extractBaseOpcodeName`, `buildCanonicalOpcodeMapping`, `buildRegisterOperandMapping`, `generateStorage`, `MIR2VecVocabProvider::readVocabulary`, `MIREmbedder`, `SymbolicMIREmbedder`.
- Dependencies: JSON vocab parsing via `ir2vec::VocabStorage`, `MachineModuleInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineRegisterInfo`, depth-first traversal of reachable MBBs, and regex-based opcode canonicalization.
- Integration role: ML/representation-learning support for MIR, turning instructions/blocks/functions into embedding vectors using a precomputed vocabulary keyed by canonicalized opcodes and operand classes.
- Risks: missing vocab entries silently become zero vectors and only increment `MIRVocabMissCounter`; that can hide coverage gaps. Base-opcode extraction is deliberately simplistic and documented as imperfect for some target naming schemes.
- Study notes: separate the system into vocabulary construction/parsing vs embedding consumption. Symbolic mode simply sums opcode and operand vectors; there is no learned context model here.

## `sources/llvm-project/llvm/lib/CodeGen/MIRCanonicalizerPass.cpp`
- Purpose: canonicalization pass for MIR diffs/tests by renaming vregs deterministically, locally propagating copies, and pseudo-rescheduling instructions.
- Important symbols/configuration: hidden option `canon-nth-function`, `GetRPOList`, `rescheduleCanonically`, `rescheduleLexographically`, `propagateLocalCopies`, `doDefKillClear`, `runOnBasicBlock`, `VRegRenamer`.
- Dependencies: `MIRVRegNamerUtils`, reverse postorder CFG traversal, `MachineRegisterInfo`, local block splicing, stringified instruction ordering.
- Integration role: test/debugging infrastructure rather than optimization. It makes MIR output more stable across unrelated pass/schedule variation.
- Risks: “pseudo-scheduling” is intentionally heuristic and local. It ignores loads/stores, treats some defs as pseudo-idempotent, and clears kill/dead flags, so it should not be mistaken for a semantics-preserving production optimization pass without verifier support.
- Study notes: three main transforms happen per block in order: copy propagation, local rescheduling, vreg renaming. The scheduling logic relies on printed instruction text for lexicographic ordering.

## `sources/llvm-project/llvm/lib/CodeGen/MIRFSDiscriminator.cpp`
- Purpose: machine-function pass that adds flow-sensitive discriminators into instruction debug locations for profiling/sample correlation.
- Important symbols/configuration: global option `improved-fs-discriminator`, `MIRAddFSDiscriminators::runOnMachineFunction`, `getCallStackHashV0`, `getCallStackHash`, use of `LowBit`/`HighBit`/`FSDiscriminatorPass`, pseudo-probe-aware behavior.
- Dependencies: debug metadata (`DILocation`), pseudo-probe metadata, sample-profile utilities, CFG iteration over machine instructions, discriminator encoding helpers declared elsewhere.
- Integration role: augments MIR debug locations so same source line in different control-flow contexts gets distinguishable discriminators, improving profiling precision.
- Risks: encoding space is bounded by discriminator bit ranges; collisions/encoding failures are possible and explicitly logged/skipped. Behavior differs materially between old and improved modes.
- Study notes: the pass keys uniqueness on `(filename, line/probe-id, existing discriminator, call-stack hash)` and assigns per-BB variants only when duplicates appear across blocks.

## `sources/llvm-project/llvm/lib/CodeGen/MIRNamerPass.cpp`
- Purpose: simple MIR readability pass that renames virtual registers deterministically.
- Important symbols/configuration: `MIRNamer::runOnMachineFunction`, reverse postorder traversal, `VRegRenamer`.
- Dependencies: `MIRVRegNamerUtils`, `MachineRegisterInfo`, RPO over machine CFG.
- Integration role: lighter-weight sibling of `MIRCanonicalizer`; it only renames vregs and preserves CFG.
- Risks: no scheduling/copy propagation, so output stability is limited to register naming. Behavior depends on RPO numbering of blocks.
- Study notes: this is the minimal entry point to inspect if the goal is “readable MIR names” without broader canonicalization effects.
