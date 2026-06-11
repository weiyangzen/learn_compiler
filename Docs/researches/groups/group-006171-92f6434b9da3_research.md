## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GIMatchTableExecutorImpl.h`
- Purpose: header-only implementation of `GIMatchTableExecutor::executeMatchTable`, the bytecode interpreter that drives GlobalISel pattern matching and rule application.
- Important symbols/configuration: templated on target executor/predicate/renderer types; maintains `MatcherState`, `CurrentIdx`, `OnFailResumeAt`, `OutMIs`, delayed `initializeBuilder()`, `handleReject()`, `propagateFlags()`, and byte readers (`readULEB`, `readS8`, `readU16/U32/U64`).
- Dependencies: tightly coupled to `MachineIRBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `GISelChangeObserver`, and `ExecInfo` tables (`TypeObjects`, `FeatureBitsets`, `TypeIDMap`, complex predicates, custom renderers).
- Integration role: executes both `GIM_*` match opcodes and `GIR_*` rewrite opcodes, so it is the core runtime behind generated GlobalISel match tables used by selectors/combiners/legalizers.
- Risks: correctness depends on bytecode/table well-formedness and state invariants; many operations assume prior `State.MIs[...]` initialization and valid operand kinds; control flow is stateful (`try`/resume stack, switch jump tables), making debugging and extension error-prone.
- Study notes: read this as a VM with two phases interleaved: predicate checks (`GIM_*`) and mutation/build actions (`GIR_*`); observer callbacks and `propagateFlags()` are important for downstream analyses and correctness after rewrites.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelChangeObserver.h`
- Purpose: defines the notification interface for MIR mutations performed by GlobalISel passes.
- Important symbols/configuration: abstract `GISelChangeObserver` with `erasingInstr`, `createdInstr`, `changingInstr`, `changedInstr`, plus ABI-exposed bulk hooks `changingAllUsesOfReg` and `finishedChangingAllUsesOfReg`; `GISelObserverWrapper` fans events out to multiple observers.
- Dependencies: uses `MachineFunction::Delegate` to observe insertion/removal, `SmallPtrSet` to track “changing all uses” state, and several RAII installers for scoped registration.
- Integration role: provides the common observation contract shared by legalizer, combiner, selector, worklists, and any caching analysis that must stay synchronized with MIR edits.
- Risks: comments explicitly warn that duplicate notifications may happen; observers must be idempotent or deduplicate. The wrapper forwards `created/erasing` through `MachineFunction::Delegate`, but not every mutation path automatically implies `changing/changed`.
- Study notes: the RAII installer classes are the operational entry point for attaching observers safely around a pass or subphase; the distinction between delegate callbacks and explicit mutation callbacks matters.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelValueTracking.h`
- Purpose: declares a GlobalISel value-analysis utility for known bits, sign bits, alignment, valid shift ranges, and floating-point class information on MIR registers.
- Important symbols/configuration: `GISelValueTracking` stores `MF`, `MRI`, `TargetLowering`, `DataLayout`, `MaxDepth`; key APIs include `getKnownBits`, `computeNumSignBits`, `computeKnownAlignment`, `getValidShiftAmountRange`, and `computeKnownFPClass`.
- Dependencies: tied to `GISelChangeObserver`, `MachineFunctionPass`, new PM analysis APIs, `KnownBits`, `KnownFPClass`, `APInt/APFloat`, and `TargetLowering`.
- Integration role: analysis service for legalizer/combiner/selector-style optimizations that need bit-level facts without referring back to LLVM IR.
- Risks: recursion depth is bounded by `MaxDepth`, so precision is intentionally incomplete; this header shows a non-caching observer implementation, so users expecting incremental invalidation support need a different subclass/implementation.
- Study notes: there are both legacy and new-pass-manager wrappers; the observer hooks are no-ops here, which is a signal that the base implementation is stateless and recomputes on demand.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelWorkList.h`
- Purpose: lightweight worklist for `MachineInstr *` with stable indices and cheap removals.
- Important symbols/configuration: template `GISelWorkList<N>` stores `SmallVector<MachineInstr *, N>` plus `DenseMap<MachineInstr *, unsigned>`; supports `deferred_insert`, `finalize`, `insert`, `remove`, `pop_back_val`, `clear`.
- Dependencies: only depends on LLVM ADT containers and forward-declared `MachineInstr`.
- Integration role: utility for iterative GISel passes that need deduplicated scheduling without `SetVector`’s element-shifting costs.
- Risks: `deferred_insert` bypasses duplicate checks until `finalize`; using the worklist before finalization is guarded only by ABI-breaking asserts. `pop_back_val` skips null tombstones but assumes the logical worklist is non-empty.
- Study notes: the central design choice is tombstoning removed entries in the vector while keeping membership in the map authoritative.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GenericMachineInstrs.h`
- Purpose: declares typed wrapper views over `MachineInstr` for generic GlobalISel opcodes.
- Important symbols/configuration: base `GenericMachineInstr`, memory wrappers (`GMemOperation`, `GLoadStore`, `GAnyLoad`, `GAnyStore`), vector/merge wrappers (`GMergeLikeInstr`, `GUnmerge`, `GShuffleVector`), arithmetic/comparison/cast wrappers (`GBinOp`, `GAnyCmp`, `GCastOp`, etc.), and intrinsic/reduction/phi wrappers.
- Dependencies: relies on `MachineInstr`, `MachineMemOperand`, `TargetOpcode`, LLVM IR constants/instruction enums, and `Casting.h` `classof` conventions.
- Integration role: gives GlobalISel code readable, opcode-specific accessors without bespoke operand-index arithmetic scattered throughout passes.
- Risks: wrappers encode fixed operand layouts; misuse on the wrong opcode is only protected by `classof`/caller discipline. This file is API surface, not validation logic.
- Study notes: most wrappers are zero-cost “views”; `classof` functions document the intended opcode families and are useful as a map of generic opcode taxonomy.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/IRTranslator.h`
- Purpose: declares the `IRTranslator` machine-function pass that lowers LLVM IR into generic MIR for GlobalISel.
- Important symbols/configuration: large translation surface (`translate*` methods for loads/stores/calls/intrinsics/branches/switches/atomics/debug info/etc.); `ValueToVRegInfo` maps IR `Value` to flattened vregs/offsets using bump allocators; maintains `MachinePreds`, `PendingPHIs`, `FrameIndices`, `SwiftError`, builders, analysis pointers, `EnableOpts`, `HasTailCall`, and stack protector state.
- Dependencies: central dependency hub across `CallLowering`, `MachineIRBuilder`, `FunctionLoweringInfo`, `SwitchLoweringUtils`, `SwiftErrorValueTracking`, `TargetLowering`, alias/debug/remark infrastructure, and LLVM IR classes.
- Integration role: entry point from IR into the GlobalISel pipeline; produces the generic MIR later consumed by legalization, regbankselect, and instruction selection.
- Risks: very stateful pass with many side maps and deferred fixups (`PendingPHIs`, constant materialization, split CFG bookkeeping). Several stubs still return `false`, so unsupported IR constructs must be handled by caller policy or fallback paths outside this header.
- Study notes: `ValueToVRegInfo` is important because aggregates are flattened to multiple registers/offsets; `MachinePreds` shows that IR-to-MIR CFG translation is not always 1:1, especially around switches and EH.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InlineAsmLowering.h`
- Purpose: declares the helper responsible for lowering LLVM inline asm calls into MIR `INLINEASM`-style operands.
- Important symbols/configuration: `InlineAsmLowering` stores `const TargetLowering *TLI`; public `lowerInlineAsm(...)` takes a callback that materializes vregs for IR values; overridable `lowerAsmOperandForConstraint(...)` handles constraint-specific operand lowering.
- Dependencies: depends on `CallBase`, `MachineIRBuilder`, `MachineOperand`, `Register`, `TargetLowering`, and a `std::function` callback.
- Integration role: target-assisted subcomponent used by IR translation when encountering inline asm, separating generic orchestration from target-specific constraint handling.
- Risks: success is constraint-sensitive and target-sensitive; the API returns `bool` failure, so unsupported constraints or operand forms must be handled by higher layers.
- Study notes: the callback-based design keeps this class decoupled from the translator’s specific value-to-vreg storage while still allowing reuse.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelect.h`
- Purpose: declares the `InstructionSelect` pass that converts legal, regbank-selected generic MIR into target instructions.
- Important symbols/configuration: requires `IsSSA`, `Legalized`, `RegBankSelected`; sets `Selected`; stores `InstructionSelector *ISel`, `GISelValueTracking *VT`, optional profile/frequency analyses, `OptLevel`; main entrypoints are `runOnMachineFunction`, `selectMachineFunction`, and `selectInstr`.
- Dependencies: depends on `MachineFunctionPass`, `InstructionSelector`, `GISelValueTracking`, and profile analyses.
- Integration role: pass-level driver around the target-provided selector, responsible for walking the machine function in the required order and enforcing pipeline preconditions/postconditions.
- Risks: postcondition is strict: no remaining pre-isel generic opcodes. Failures here typically mean target selector gaps or upstream legalization/regbank selection issues.
- Study notes: comments specify traversal strategy: post-order over blocks, reverse order within blocks. That ordering is part of the contract when reasoning about mutations during selection.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelector.h`
- Purpose: declares the target-facing selector interface and ties it to the generic match-table executor.
- Important symbols/configuration: `InstructionSelector` derives from `GIMatchTableExecutor`; core virtual `select(MachineInstr &)` must produce only target-specific instructions; exposes `MORE` for optimization remarks and `AllObservers` for mutation notifications.
- Dependencies: directly depends on `GIMatchTableExecutor` and forward-declared `GISelObserverWrapper`.
- Integration role: this is the per-target implementation hook used by the `InstructionSelect` pass; generated match tables and custom renderers/predicates are expected to live behind subclasses of this API.
- Risks: comments explicitly say instruction-select observers do not receive `changingInstr/changedInstr`; clients depending on fine-grained mutation tracking during selection must account for that limitation.
- Study notes: because it inherits the match-table executor, selector implementations can mix generated matcher tables with custom C++ logic in one abstraction.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegacyLegalizerInfo.h`
- Purpose: deprecated-but-still-used legality description framework for GlobalISel operations.
- Important symbols/configuration: `LegacyLegalizeActions::LegacyLegalizeAction` enum; `InstrAspect`; `LegacyLegalizeActionStep`; `LegacyLegalizerInfo` stores per-opcode/type legality tables and size-change strategies for scalars, vector elements, pointer address spaces, and vector element counts.
- Dependencies: uses `LLT`, `TargetOpcode`, `DenseMap`, `unordered_map`, `std::function`, and `LegalityQuery`.
- Integration role: target-side policy object that answers “what legalization step should happen next?” for old-style GlobalISel legalization flows.
- Risks: callers must invoke `computeTables()` after populating rules; otherwise queries may be wrong. The design is complex and stateful, with separate temporary specification structures and derived query tables.
- Study notes: the helper strategy functions (`widenToLargerTypesAndNarrowToLargest`, `moreToWiderTypesAndLessToWidest`, etc.) encode common legalization policies; the comments around `SizeAndActionsVec` are the best guide to the table model.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegalizationArtifactCombiner.h`
- Purpose: helper for removing legalization-introduced artifacts such as `G_TRUNC`, `G_[ZSA]EXT`, merges/unmerges, and related redundant structure.
- Important symbols/configuration: `LegalizationArtifactCombiner` holds `MachineIRBuilder`, `MRI`, `LegalizerInfo`, optional `GISelValueTracking *VT`; major combines include `tryCombineAnyExt/ZExt/SExt/Trunc/UnmergeValues/Extract`; nested `ArtifactValueFinder` traces source bits through merges, unmerges, inserts, extends, truncs, and undef.
- Dependencies: depends heavily on `GenericMachineInstrs`, `MIPatternMatch`, `Utils`, `LegalizerInfo`, `GISelChangeObserver`, `MachineIRBuilder`, and `GISelValueTracking`.
- Integration role: local cleanup engine used after or during legalization to collapse mechanically introduced type-adjustment scaffolding and reduce later legalize/select burden.
- Risks: many transforms are legality-sensitive and observer-sensitive; the code eagerly deletes dead instructions in some recursive cases to avoid temporary MIR invalidity. Bit-range reasoning across merges/unmerges is subtle and easy to break.
- Study notes: this file is both peephole combiner and value-slicing utility. `ArtifactValueFinder` is the most conceptually important part if studying how GlobalISel reasons through artifact chains.

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Legalizer.h`
- Purpose: declares the GlobalISel `Legalizer` pass and its top-level machine-function legalization entrypoint.
- Important symbols/configuration: `Legalizer` is a `MachineFunctionPass`; `MFResult` reports `{Changed, FailedOn}`; pass properties require SSA and set `Legalized` while clearing `NoPHIs`/`NoVRegs`; static `legalizeMachineFunction(...)` takes legality info, observers, lost-debug-location observer, MIR builder, libcall lowering, and value tracking.
- Dependencies: depends on `GISelValueTracking`, `MachineFunctionPass`, `MachineIRBuilder`, `LegalizerInfo`, `GISelChangeObserver`, and libcall/debug helpers.
- Integration role: pipeline stage between IR translation and instruction selection that rewrites target-illegal generic MIR into forms expected to be selectable.
- Risks: legalization failure is surfaced as `FailedOn` instruction; because the pass clears strong machine-function properties on exit, downstream stages depend on full completion, not partial progress.
- Study notes: this header is intentionally thin; the important architectural point is that legalization is exposed both as a pass and as a reusable static routine for other callers.
