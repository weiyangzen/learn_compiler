## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundle.h`
- Purpose: declares bundle-finalization utilities plus operand/register analysis helpers for machine-instruction bundles, where a synthetic `BUNDLE` MI summarizes a tightly coupled instruction group.
- Important symbols: `finalizeBundle`/`finalizeBundles` create the `BUNDLE`, mark internal reads, and copy externally visible defs/uses; `getBundleStart`/`getBundleEnd` walk `isBundledWithPred/Succ`; `MIBundleOperandIteratorBase` and `mi_bundle_ops` flatten operands across a bundle; `VirtRegInfo`/`PhysRegInfo` and `Analyze*InBundle` expose per-register bundle-level effects.
- Dependencies: relies on `MachineBasicBlock`, `MachineInstr`, `MachineOperand`, pass-manager mixins, and register-analysis types like `LaneBitmask`, `MachineRegisterInfo`, `TargetRegisterInfo`.
- Integration role: foundational for any pass that must treat a bundle as one scheduling or semantic unit while still inspecting member instructions and operands.
- Risks: bundle correctness depends on `InsideBundle` flags and internal-read marking staying consistent; the `end()` helpers use `instr_begin()->operands_end()` via `const_cast`, which assumes the block has a usable instruction list/sentinel context; analysis comments explicitly require “fresh iterator” usage.
- Study notes: pair this with `MachineRegisterInfo` bundle iterators and `MachineInstrBundleIterator.h`; understand the distinction between bundle-internal dataflow and externally visible defs/uses.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundleIterator.h`
- Purpose: defines a bidirectional iterator that skips bundled interior instructions so clients walk top-level bundle heads only.
- Important symbols: `MachineInstrBundleIteratorTraits` specializes forward/reverse and const/non-const ilist iterator types; `MachineInstrBundleIteratorHelper` implements bundle-boundary logic; `MachineInstrBundleIterator` wraps an ilist iterator and overloads comparisons against raw ilist iterators, pointers, and references.
- Dependencies: built on `simple_ilist`/`ilist` iterator APIs and `MachineInstr` bundling predicates.
- Integration role: provides the canonical iteration abstraction for `MachineBasicBlock` bundle-aware traversal without every client reimplementing skip logic.
- Risks: constructors assert that the initial instruction is not bundled-with-pred, so callers must normalize to bundle begin first; reverse/forward conversion semantics intentionally mirror `std::reverse_iterator` and are easy to misuse at range boundaries.
- Study notes: compare its behavior with `getBundleStart/getBundleEnd` from `MachineInstrBundle.h`; note the distinction between “same node” reverse conversion and “same range” explicit conversion.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineJumpTableInfo.h`
- Purpose: owns machine-level jump table metadata for lowered switches inside a `MachineFunction`.
- Important symbols: `MachineJumpTableEntry` stores destination `MachineBasicBlock*`s plus inferred `MachineFunctionDataHotness`; `MachineJumpTableInfo::JTEntryKind` encodes emission formats such as block addresses, gp-relative forms, label differences, inline entries, and target-custom 32-bit entries; mutation APIs include `createJumpTableIndex`, `RemoveJumpTable`, `RemoveMBBFromJumpTables`, `ReplaceMBBInJumpTables`, and hotness update.
- Dependencies: forward-declared `DataLayout`, `raw_ostream`, `MachineBasicBlock`, and hotness enum; printing is handled elsewhere.
- Integration role: bridges MIR jump-table operands (`MO_JumpTableIndex`) to target/object emission decisions and CFG maintenance.
- Risks: removal is logical (`MBBs.clear()`) rather than structural deletion, so clients must treat empty entries as dead; block replacement/removal must stay synchronized with CFG rewrites.
- Study notes: connect this with `MachineOperand::MO_JumpTableIndex` and `MachinePointerInfo::getJumpTable`; entry kind directly affects emitted relocations and PIC strategy.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLICM.h`
- Purpose: declares new-pass-manager machine LICM pass types for pre-regalloc and post-regalloc hoisting.
- Important symbols: `MachineLICMBasePass<DerivedT, PreRegAlloc>` provides `run`; `EarlyMachineLICMPass` fixes `PreRegAlloc=true`; `MachineLICMPass` fixes `false`; extern template declarations avoid redundant instantiation.
- Dependencies: only `MachinePassManager.h` is included here; implementation and analyses live elsewhere.
- Integration role: this is a thin public pass interface for pipeline construction.
- Risks: behavior differences are encoded only by the `PreRegAlloc` template boolean here, so actual semantics must be studied in the implementation before changing pass ordering.
- Study notes: read with `MachineLoopInfo.h`, dominator info, and memory/register side-effect machinery to understand hoist legality.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLateInstrsCleanup.h`
- Purpose: declares a late cleanup pass for already-allocated machine instructions.
- Important symbols: `MachineLateInstrsCleanupPass::run`; `getRequiredProperties()` returns `MachineFunctionProperties().setNoVRegs()`.
- Dependencies: new machine pass manager only.
- Integration role: acts as a late-stage canonicalization/sanitation pass and advertises that it expects physical-register-only MIR.
- Risks: the `NoVRegs` precondition is the key contract; running it too early should trip property verification in debug configurations.
- Study notes: pair with `MFPropsModifier` in `MachinePassManager.h` to see how required properties are enforced.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopInfo.h`
- Purpose: defines machine-CFG natural loop analysis, loop objects, printer/wrapper passes, and graph traits.
- Important symbols: `MachineLoop` extends `LoopBase` with machine-specific helpers like `getTopBlock`, `getBottomBlock`, `findLoopControlBlock`, `getStartLoc`, `getLoopID`, and `isLoopInvariant`; `MachineLoopInfo` extends `LoopInfoBase` and adds `invalidate`, `findLoopPreheader`, and `calculate`; both new-PM (`MachineLoopAnalysis`, printer) and legacy (`MachineLoopInfoWrapperPass`) interfaces are exposed.
- Dependencies: `MachineBasicBlock`, `MachineFunctionPass`, pass manager, CFG/debug metadata, dominator tree, and `GenericLoopInfo`.
- Integration role: core loop analysis for machine LICM, pipelining, peeling, and region formation.
- Risks: loop invariance at MIR level is stricter than IR-level intuition because explicit physreg accesses and hidden side effects matter; `findLoopPreheader` has speculative and multi-loop-preheader modes that affect safety.
- Study notes: understand the distinction between structural loop queries inherited from `LoopBase` and MIR-specific legality/debug metadata helpers added here.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopUtils.h`
- Purpose: declares a targeted CFG transform for peeling a single-block machine loop.
- Important symbols: `LoopPeelDirection` chooses front vs back peel; `PeelSingleBlockLoop` clones the loop block, rewrites PHIs, and inserts an unconditional branch.
- Dependencies: `MachineBasicBlock`, `MachineRegisterInfo`, `TargetInstrInfo`.
- Integration role: small utility used by loop transforms that need one-iteration duplication after instruction selection.
- Risks: preconditions are strict: exactly one self-successor and one self-predecessor among two successors/predessors; trip count is explicitly not updated, so surrounding analyses or metadata may become stale if callers assume otherwise.
- Study notes: useful to pair with `MachineLoopInfo` and PHI handling in `MachineSSAUpdater`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineMemOperand.h`
- Purpose: models machine-level memory accesses, including aliasing metadata, size/type, alignment, and atomic semantics.
- Important symbols: `MachinePointerInfo` abstracts pointer provenance from either IR `Value*` or `PseudoSourceValue*`, with helpers like `getFixedStack`, `getJumpTable`, `getGOT`, `getStack`; `MachineMemOperand::Flags` encode load/store/volatile/non-temporal/dereferenceable/invariant plus target bits; constructors accept either `LocationSize` or `LLT`; query APIs expose address space, size, align, AA metadata, range metadata, and atomic ordering/scope.
- Dependencies: `MemoryLocation`, `PseudoSourceValue`, `LLT`, LLVM IR metadata/types, atomic ordering, `DataLayout`.
- Integration role: central backend memory-dependence unit used by schedulers, alias analysis, legalization, and MIR printing.
- Risks: `getSize()` returns imprecise `beforeOrAfterPointer()` when `LLT` is invalid, so consumers must not assume precise byte counts; equality ignores atomic ordering fields, which matters if reused as a notion of semantic identity; pointer provenance and offset carry stack/jump-table special cases rather than just raw addresses.
- Study notes: study together with `MachineInstr` memory operand lists and scheduler dependence builders; note the split between base alignment and effective alignment (`getAlign()`).

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfo.h`
- Purpose: owns module-scope machine-codegen state, especially `MachineFunction` ownership, `MCContext`, and target-specific per-module side data.
- Important symbols: `MachineModuleInfoImpl` is the extensibility base with deterministic stub-sorting helpers; `MachineModuleInfo` stores target/context/module pointers, the IR-`Function` to `MachineFunction` map, unique numbering, and `getOrCreateMachineFunction`/`deleteMachineFunctionFor`/`insertFunction`; `getObjFileInfo<T>` lazily materializes a target-specific `MachineModuleInfoImpl`; wrapper and analysis classes expose legacy/new-PM interfaces.
- Dependencies: `DenseMap`, `PointerIntPair`, `MCContext`, `MCSymbol`, IR pass manager, `TargetMachine`.
- Integration role: the owner of machine functions across the codegen pipeline and the anchor point for object-format-specific state.
- Risks: new-PM note explicitly says clients should not use `getOrCreateMachineFunction` directly in analysis-driven code; `MachineModuleAnalysis` intentionally does not own MMI, so lifetime discipline matters.
- Study notes: this is one of the major bridge layers between IR-level pass infrastructure and MIR/code-emission state.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfoImpls.h`
- Purpose: provides object-format-specific `MachineModuleInfoImpl` subclasses for Mach-O, ELF, COFF, and Wasm.
- Important symbols: Mach-O keeps `GVStubs`, `ThreadLocalGVStubs`, and authenticated pointer stubs; ELF keeps PIC `GVStubs`, auth stubs, and `HasSignedPersonality`; COFF keeps `GVStubs`; Wasm tracks `MachineSymbolsUsed` via `SetVector<StringRef>`.
- Dependencies: `DenseMap`, `SetVector`, base `MachineModuleInfo`, `MCSymbol`, `MCExpr`.
- Integration role: target/object-emission layers use these typed side stores to collect stubs and object-format-specific symbol data while keeping generic MMI independent of file format.
- Risks: accessors mutate internal maps by insertion on lookup, so accidental queries can create state; the stub lists are returned via sorting helpers that clear the maps, meaning retrieval is also a consumption step.
- Study notes: the authenticated-pointer stub support is ABI-relevant; read with target asm/object writers to see how these lists are consumed.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleSlotTracker.h`
- Purpose: extends `ModuleSlotTracker` so MIR printing can include slot numbers for machine-only metadata.
- Important symbols: `MachineModuleSlotTracker` stores the current IR `Function`, optional `MachineFunction`, metadata slot bounds, and helper phases `processMachineFunctionMetadata`, `processMachineModule`, and `processMachineFunction`; `collectMachineMDNodes` exposes machine metadata collection.
- Dependencies: `function_ref`, IR `ModuleSlotTracker`, `MachineModuleInfo`, `MachineFunction`.
- Integration role: printing/debugging bridge that lets MIR dumps serialize metadata references consistently with both IR and machine-only nodes.
- Risks: metadata initialization is split across module/function/machine-function phases, so stale or partial initialization could produce unstable slot numbering if used incorrectly.
- Study notes: useful mainly when studying MIR printer/debug infrastructure or any code path that calls `MachineOperand::print` with a slot tracker.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOperand.h`
- Purpose: defines the packed, trivially destructible tagged union for every machine-instruction operand kind.
- Important symbols: `MachineOperandType` spans registers, immediates, basic blocks, frame indices, constant/jump-table/target indices, globals, symbols, regmasks, metadata, CFI, intrinsic/predicate/shuffle/lane-mask, and debug instruction references; compact bitfields encode register semantics like def/use, implicit, dead/kill, renamable, undef, internal-read, early-clobber, debug, and ties; factory methods `Create*` and mutation methods `ChangeTo*` cover all kinds.
- Dependencies: `Register`, `Intrinsic`, `LaneBitmask`, target register info, metadata/symbol types, and `MachineInstr`/`MachineRegisterInfo` friendship for use-def list maintenance.
- Integration role: this is the core ABI of MIR instructions; almost every codegen analysis or transform consumes these flags and payloads.
- Risks: many queries/mutators assert on operand kind, so misuse is fail-fast only in asserts; bitfield widths constrain target flags/subregs/tie encoding; parent pointers are copied by the copy ctor pattern and must be cleared if operands escape an instruction; `readsReg()` deliberately excludes `undef` and `internal-read`, which matters in bundle analysis.
- Study notes: memorize the register flag semantics and the distinction between `isKill/isDead`, `isUndef`, and `isInternalRead`; pair with `MachineRegisterInfo` to understand use-def chains.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOptimizationRemarkEmitter.h`
- Purpose: brings LLVM optimization-remark diagnostics to machine passes, including optional hotness.
- Important symbols: `DiagnosticInfoMIROptimization` derives from `DiagnosticInfoOptimizationBase` and adds a `MachineBasicBlock*` plus `MachineArgument` for pretty-printing whole `MachineInstr`s; derived remark classes cover applied, missed, and analysis remarks with pass-name-based enablement checks; `MachineOptimizationRemarkEmitter` emits remarks, computes hotness from `MachineBlockFrequencyInfo`, and exposes `allowExtraAnalysis`; both new-PM analysis and legacy pass wrappers exist.
- Dependencies: machine pass manager, `MachineFunctionPass`, IR diagnostics/function context, optional `MachineBlockFrequencyInfo`.
- Integration role: standard diagnostics service for MIR optimizations and missed-opportunity reporting.
- Risks: `emit` only builds remarks when some remark channel is enabled, so side effects inside remark-builder lambdas would be a bug; verbose messages are gated on hotness infrastructure being available.
- Study notes: valuable for passes like pipelining or LICM that want user-visible reasons; the pass-name regex filtering mirrors IR ORE behavior.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOutliner.h`
- Purpose: declares shared data structures for machine outliner implementations and target hooks.
- Important symbols: `outliner::InstrType` classifies outline legality; `Candidate` represents one candidate sequence with block iterators, call-overhead info, lazy `LiveRegUnits` caches (`FromEndOfBlockToStartOfSeq`, `InSeq`), and availability queries; `OutlinedFunction` groups same-pattern candidates and computes outlining cost/benefit; `GlobalOutlinedFunction` adapts cost accounting for globally matched occurrences.
- Dependencies: `LiveRegUnits`, `MachineFunction`, `MachineRegisterInfo`, `MachineStableHash`.
- Integration role: the contract between generic outliner search/costing and target-specific legality/call/frame construction.
- Risks: candidate liveness helpers require `tracksLiveness()` and assert otherwise; cost/benefit is target-dependent and stored partly per-candidate, partly per-group, so stale call/frame overhead breaks selection quality; ordering `operator<` is reversed by start index to preserve indices during rewriting.
- Study notes: understand the two liveness ranges exactly: inside sequence vs sequence-to-end-of-block; benefit is byte-oriented here, not just instruction count.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassManager.h`
- Purpose: defines machine-function pass-manager support for the new pass manager, including analysis proxies and property tracking.
- Important symbols: `MFPropsModifier` is RAII that verifies required `MachineFunctionProperties`, clears properties on entry, and sets properties on exit based on pass traits; module/function proxies expose `MachineFunctionAnalysisManager`; `FunctionAnalysisManagerMachineFunctionProxy` exposes outer IR function analyses to machine passes; `FunctionToMachineFunctionPassAdaptor` runs a machine pass from the IR function pipeline; `MachineFunctionPassManager` aliases `PassManager<MachineFunction>`.
- Dependencies: function extras, `MachineFunction`, `MachineFunctionAnalysisManager`, IR pass manager internals, error support.
- Integration role: backbone of the new machine-pass pipeline and cross-IR-unit analysis plumbing.
- Risks: property enforcement is debug-only verification plus RAII mutation, so incorrect `getRequired/Set/ClearedProperties` declarations cause hard-to-debug pipeline bugs; invalidation rules across module/function/machine levels are subtle and spread across proxy types.
- Study notes: this file explains how MIR avoids IR adaptor nesting while still borrowing IR analyses; follow `MFPropsModifier` when studying pass preconditions like `NoVRegs`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassRegistry.h`
- Purpose: implements legacy-style registry/listener infrastructure for machine pass constructors and command-line parsing.
- Important symbols: `MachinePassRegistryListener` observes add/remove events; `MachinePassRegistryNode` stores name/description/constructor; `MachinePassRegistry` maintains the linked list, default constructor, and listener; `RegisterPassParser` wires a registry into `cl::parser` options and updates dynamically as nodes appear/disappear.
- Dependencies: `StringRef`, `Passes.h`, `CommandLine`.
- Integration role: supports pass selection/registration mechanisms in older codegen infrastructure and CLI-driven pass choice.
- Risks: the registry intentionally has no constructor to avoid static-init-order problems, so correct zero-initialization assumptions matter; `setDefault(StringRef)` asserts if the name was never registered.
- Study notes: this is legacy infrastructure compared to `MachinePassManager.h`; useful when tracing older target pass registries and `cl::opt` plumbing.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePipeliner.h`
- Purpose: declares LLVM’s machine software pipeliner, centered on Swing Modulo Scheduling and optional window scheduling.
- Important symbols: `MachinePipeliner` legacy pass caches loop/target state and dispatches scheduling; `SwingSchedulerDDGEdge`, `LoopCarriedEdges`, and `SwingSchedulerDDG` provide an explicit dependence-graph abstraction with loop-carried/validation-only edges; `SwingSchedulerDAG` extends `ScheduleDAGInstrs` to compute MII, recurrences, node order, dependence mutations, and final schedule emission; `NodeSet` ranks recurrence groups; `ResourceManager` models DFA/MRT resource reservation and resource-constrained MII; `SMSchedule` stores cycle-to-SUnit placement, validates/normalizes, and finalizes the pipelined kernel.
- Dependencies: extensive scheduler stack: DFA packetizer, dominators, ORE, machine scheduler, register class info, schedule DAGs, alias analysis, target itinerary/model data, window scheduler.
- Integration role: one of the most complex machine loop transforms, combining dependence analysis, resource modeling, register pressure heuristics, and final MIR rewriting.
- Risks: many algorithms assume tracked liveness, valid loop structure, and sched-model support; loop-carried dependence handling is partly layered on top of `SUnit` rather than native to it, which the comments call out as historically awkward; schedule validation and “extra” edges preserve behavior that may not be theoretically minimal.
- Study notes: start with `MachinePipeliner`, then `SwingSchedulerDDG`, then `SwingSchedulerDAG::schedule`; pay attention to how anti-deps on PHIs are converted into distance-1 data deps, and how `ResourceManager` switches between DFA and MRT models.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePostDominators.h`
- Purpose: exposes post-dominator tree analysis for machine CFGs.
- Important symbols: explicit instantiations for `DominatorTreeBase<MachineBasicBlock, true>` and `DomTreeBuilder` operations; `MachinePostDominatorTree` adds `invalidate` and array-based `findNearestCommonDominator`; new-PM analysis/printer and legacy wrapper pass are provided.
- Dependencies: `MachineDominators.h`, compiler ABI macros.
- Integration role: used by machine region analysis and any transform needing post-dominance in MIR.
- Risks: `findNearestCommonDominator(ArrayRef<...>)` can return `nullptr` when the common node is the virtual root, so callers must handle non-real dominance roots.
- Study notes: pair with `MachineRegionInfo.h`, which requires both dominators and post-dominators.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineRegionInfo.h`
- Purpose: specializes LLVM’s generic region analysis framework for `MachineFunction`.
- Important symbols: `RegionTraits<MachineFunction>` binds region analysis to `MachineBasicBlock`, machine dom/postdom/frontier, `MachineInstr`, and `MachineLoop`; `MachineRegionNode`, `MachineRegion`, and `MachineRegionInfo` are typed wrappers around generic region base classes; `MachineRegionInfoPass` exposes legacy analysis; graph-traits specializations let clients traverse nested machine regions.
- Dependencies: region analysis/iterator headers, machine dominator frontier, dominators, loops, function pass infrastructure.
- Integration role: region-based machine optimizations can reuse generic SESE-region infrastructure on MIR CFGs.
- Risks: correctness depends on dominator, post-dominator, and dominance-frontier analyses being consistent with current CFG; template-heavy reinterpret-cast-style node conversions mean type misuse would be catastrophic, though guarded by assertions.
- Study notes: this header is mostly adaptation glue; the real mental model comes from generic `RegionInfo` APIs plus machine CFG specifics.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineRegisterInfo.h`
- Purpose: central registry for virtual/physical register metadata, use-def chains, live-ins, register classes/banks/types, and reserved/used physreg state.
- Important symbols: delegate hooks notify new/cloned vregs; `VRegInfo` maps vregs to `(RegClassOrRegBank, use-def head)`; many iterator families walk reg operands/instructions/bundles with or without debug uses; APIs manage SSA/liveness state, CSR updates, reserved regs, reg classes/banks/types, allocation hints, live-ins, and utility queries like `getVRegDef`, `replaceRegWith`, `hasOneNonDBGUse`; nested `defusechain_iterator` implementations rely on `MachineOperand` intrusive links.
- Dependencies: `MachineBasicBlock`, `MachineFunction`, `MachineInstr`, `MachineInstrBundle`, `MachineOperand`, register banks/classes/subtarget info, `LLT`, lane masks, many ADT containers.
- Integration role: arguably the core mutable analysis/state object for MIR register semantics, shared by nearly every codegen pass.
- Risks: many APIs assume SSA or tracked liveness and do not enforce it beyond comments/asserts; use-def lists are intrusive through `MachineOperand`, so manual operand mutation must preserve list integrity; incomplete virtual registers are intentionally dangerous outside brief construction windows.
- Study notes: understand three orthogonal vreg attributes here: register class/bank, low-level type, and use-def head; also study the difference between operand iteration by operand, by instruction, and by bundle.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineSSAContext.h`
- Purpose: specializes generic SSA utilities for machine IR.
- Important symbols: `instrs(const MachineBasicBlock&)` forwards to BB instruction range; `GenericSSATraits<MachineFunction>` binds SSA utilities to `MachineBasicBlock`, `MachineInstr`, `Register`, and `MachineOperand`; `MachineSSAContext` is the alias of `GenericSSAContext<MachineFunction>`.
- Dependencies: `GenericSSAContext`, `MachineBasicBlock`, `Printable`.
- Integration role: adapter layer so generic SSA algorithms can reason about MIR with `Register` values.
- Risks: very thin wrapper; any assumptions inherited from generic SSA utilities must still hold for MIR’s virtual-register SSA form.
- Study notes: read alongside `MachineRegisterInfo::isSSA()` and `MachineSSAUpdater.h` for practical SSA maintenance.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineSSAUpdater.h`
- Purpose: declares a utility for repairing SSA after unstructured machine transformations that replace one value with per-block alternative vregs.
- Important symbols: `MachineSSAUpdater` tracks per-block available values through opaque storage `AV`, remembers current `MachineRegisterInfo::VRegAttrs`, optional collection of inserted PHIs, and exposes `Initialize`, `AddAvailableValue`, `HasValueForBlock`, `GetValueAtEndOfBlock`, `GetValueInMiddleOfBlock`, and `RewriteUse`.
- Dependencies: `MachineRegisterInfo`, `Register`, forward declarations for basic blocks/instructions/operands, `TargetInstrInfo`.
- Integration role: helper for code duplication, edge/block splitting, and other MIR rewrites that would otherwise manually synthesize machine PHIs.
- Risks: `GetValueInMiddleOfBlock` handles the subtle case where a local definition appears after the use, so callers must choose end-of-block vs middle-of-block APIs correctly; debug-only rewrites may request `ExistingValueOnly` to avoid codegen mutation.
- Study notes: pair with machine PHI semantics and `MachineLoopUtils`/CFG transforms; the stored `VRegAttrs` shows it preserves both class/bank and LLT compatibility, not just raw register numbers.
