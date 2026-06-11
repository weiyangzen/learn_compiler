## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineConstantPool.h`
- Purpose: declares the per-`MachineFunction` constant pool abstraction used when constants cannot stay as direct instruction operands and must be materialized in memory via constant-pool indexes.
- Important symbols: `MachineConstantPoolValue` is the target-specific extension point with size, CSE identity, reuse lookup, and printing hooks; `MachineConstantPoolEntry` is a tagged union of `Constant*` vs `MachineConstantPoolValue*` plus `Align`; `MachineConstantPool` owns the entry vector, overall `PoolAlignment`, a `DenseSet` tracking machine CPVs sharing entries, and the `DataLayout`.
- Dependencies/integration: depends on LLVM IR `Constant`, `Type`, `DataLayout`, `SectionKind`, `Align`, and is referenced indirectly through `MO_ConstantPoolIndex` machine operands during MIR/code emission.
- Risks: union/tag discipline is manual; target-specific `MachineConstantPoolValue` implementations must make `getExistingMachineCPValue` and `addSelectionDAGCSEId` consistent or entry sharing/CSE can go wrong; relocation and section classification are conservative APIs and easy backend footguns.
- Study notes: track the split between generic IR constants and target-defined pool values; `MachineConstantPool` lifetime is function-scoped and layout decisions are deferred until assembly/object emission phases.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineConvergenceVerifier.h`
- Purpose: provides the MIR-specific alias `MachineConvergenceVerifier` by specializing generic convergence verification for machine SSA.
- Important symbols: `using MachineConvergenceVerifier = GenericConvergenceVerifier<MachineSSAContext>;`.
- Dependencies/integration: thin wrapper over `GenericConvergenceVerifier` plus `MachineSSAContext`; this is type plumbing for passes/verifiers operating on MIR convergence control.
- Risks: almost all behavior is out-of-line in the generic template/context; this header gives no machine-specific policy beyond choosing the SSA context.
- Study notes: useful mainly as a signpost that convergence verification exists for MIR and reuses the same generic framework as IR-level variants.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCopyPropagation.h`
- Purpose: declares the new-pass-manager machine copy propagation pass.
- Important symbols: `MachineCopyPropagationPass`, constructor flag `UseCopyInstr`, `run(MachineFunction&, MachineFunctionAnalysisManager&)`, and required property `NoVRegs`.
- Dependencies/integration: depends on `MachinePassManager`; the `NoVRegs` requirement means it is post-register-allocation or otherwise only valid once virtual registers are gone.
- Risks: `UseCopyInstr` suggests target/pipeline-sensitive behavior; because the pass requires physical-register MIR, misuse earlier in the pipeline should be rejected by property checking.
- Study notes: small header, but the property contract is the key fact to retain.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCycleAnalysis.h`
- Purpose: exposes machine-level cycle analysis as a thin wrapper over generic cycle info, with both legacy and new-PM entry points.
- Important symbols: `MachineCycleInfo` derives from `GenericCycleInfo<MachineSSAContext>`; `MachineCycle` alias; legacy `MachineCycleInfoWrapperPass`; free helper `isCycleInvariant`; new-PM `MachineCycleAnalysis`; printer pass `MachineCycleInfoPrinterPass`.
- Dependencies/integration: built on `GenericCycleInfo`, `MachineSSAContext`, `MachineFunctionPass`, and `MachinePassManager`; intended as MIR CFG/SSA analysis infrastructure.
- Risks: correctness depends on SSA/context fidelity; the TODO explicitly says generic support is incomplete enough that `isCycleInvariant` remains machine-specific glue.
- Study notes: this file shows LLVM maintaining both pass-manager worlds in parallel; look for wrapper pass usage in older pipelines and `AnalysisInfoMixin` usage in newer ones.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDebugify.h`
- Purpose: declares the helper that attaches synthetic debug metadata to `MachineFunction` state for debug-info preservation testing.
- Important symbols: `applyDebugifyMetadataToMachineFunction(DIBuilder&, Function&, function_ref<MachineFunction*(Function&)>)`.
- Dependencies/integration: depends on IR-side `DIBuilder`, `Function`, and machine-side `MachineFunction`; the callback bridges from IR `Function` to an already-created `MachineFunction`.
- Risks: debugify utilities are only as good as the supplied `MachineFunction` lookup; because this is declaration-only, lifetime/ownership of inserted metadata is not visible here.
- Study notes: this is machine-level debugify, not the more common IR-only variant; the API shape makes it reusable in both legacy and new pass managers.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDomTreeUpdater.h`
- Purpose: adapts `GenericDomTreeUpdater` to MIR dominator/post-dominator maintenance and adds block-deletion support.
- Important symbols: explicit extern template declarations for `GenericDomTreeUpdater<MachineDomTreeUpdater, MachineDominatorTree, MachinePostDominatorTree>`; `MachineDomTreeUpdater` destructor calls `flush()`; public mutation API `deleteBB`; private helpers `validateDeleteBB` and `forceFlushDeletedBB`.
- Dependencies/integration: built on `GenericDomTreeUpdater`, `MachineDominatorTree`, and forward-declared `MachinePostDominatorTree`; intended for passes mutating machine CFG while wanting maintained dominance info.
- Risks: lazy deletion is delicate: comments explicitly warn against modifying instructions in blocks queued for deletion; `validateDeleteBB` requires no predecessors and a consistent terminator state while deletion is deferred.
- Study notes: the destructor-triggered `flush()` is important operationally; the header documents invariants better than implementation details.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominanceFrontier.h`
- Purpose: declares machine-level dominance frontier analysis in legacy and new-PM forms.
- Important symbols: `MachineDominanceFrontier` deriving from `DominanceFrontierBase<MachineBasicBlock, false>`; its `invalidate`; legacy `MachineDominanceFrontierWrapperPass`; new-PM `MachineDominanceFrontierAnalysis`.
- Dependencies/integration: depends on generic dominance-frontier infra, `MachineBasicBlock`, `MachineDominatorTree`, `MachineFunctionPass`, and `MachinePassManager`.
- Risks: dominance frontiers are CFG-sensitive, so invalidation behavior matters; no preservation contract is shown here besides the explicit `invalidate`.
- Study notes: the typedef block (`DomTreeT`, `DomTreeNodeT`, `DomSetType`, iterators) is mainly convenience; the real value is exposing MIR to generic frontier algorithms.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominators.h`
- Purpose: defines MIR dominator tree data structures, builders, printer/analysis passes, and graph traits.
- Important symbols: `MachineDominatorTree` extending `DomTreeBase<MachineBasicBlock>` with MIR-specific `dominates(const MachineInstr*, const MachineInstr*)`; `DomTreeBuilder` template instantiations for calculate/update/verify; `MachineDominatorTreeAnalysis`; `MachineDominatorTreeWrapperPass`; `GraphTraits` specializations for tree traversal.
- Dependencies/integration: central CFG analysis dependency for many MIR transforms; uses `MachineBasicBlock`, `MachineInstr`, `MachinePassManager`, generic dom-tree support, and `std::optional` to lazily hold wrapper-pass state.
- Risks: same-block instruction dominance is implemented by linear scan from block begin to first match, so callers must only compare instructions in the same current block list state; wrapper pass notes verifier interaction when passes do not run.
- Study notes: this header is the main MIR dominance entry point; distinguish block dominance from instruction dominance, and note the coexistence of builder APIs, analysis passes, and graph-traits plumbing.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFrameInfo.h`
- Purpose: models the abstract machine stack frame before prologue/epilogue insertion finalizes concrete layout.
- Important symbols: `CalleeSavedInfo`; `SaveRestorePoints`; `MachineFrameInfo`; internal `StackObject` with offset/size/alignment plus many policy bits (`isImmutable`, `isSpillSlot`, `isStatepointSpillSlot`, `isCalleeSaved`, `StackID`, aliasing, extension flags, SSP layout); extensive APIs for creating fixed, spill, regular, and variable-sized objects; state for stack size, max alignment, call-frame size, frame-pointer policy, shrink-wrapping save/restore points, unsafe stack size, and several feature flags (`HasVarSizedObjects`, `HasStackMap`, `HasTailCall`, etc.).
- Dependencies/integration: used by nearly every backend phase after instruction selection; depends on `TargetFrameLowering`, `Register`, `MachineBasicBlock`, `AllocaInst`, `BitVector`; indexes are consumed through `MO_FrameIndex` operands and later resolved by PEI/frame lowering.
- Risks: object indexing is subtle because fixed objects use negative indices backed by an offset into a single `Objects` vector; dead objects are encoded by `Size == ~0ULL`; variable-sized objects by `Size == 0`; `HasTailCall` changes immutability semantics for fixed objects; stack IDs affect whether alignments contribute to `MaxAlignment`, so target-specific misuse can silently skew layout decisions.
- Study notes: this is one of the core MIR state containers. Learn the lifecycle: abstract object creation during lowering/RA, later offset assignment by PEI, then elimination of frame indices. The many boolean flags document ABI-sensitive corner cases better than most backend overviews.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunction.h`
- Purpose: the central container for MIR of one LLVM `Function`, owning machine basic blocks plus nearly all function-scoped backend state.
- Important symbols: `MachineFunctionInfo` target-extension base; `MachineFunctionProperties` bitset of pipeline invariants (`IsSSA`, `TracksLiveness`, `NoVRegs`, `Selected`, etc.); EH structs `SEHHandler` and `LandingPadInfo`; nested debugging helpers `VariableDbgInfo`, `Delegate`, `ArgRegPair`, `CallSiteInfo`, `CalledGlobalInfo`, `DebugSubstitution`, `DebugPHIRegallocPos`; major owned subsystems include `MachineRegisterInfo`, `MachineFrameInfo`, `MachineConstantPool`, jump tables, landing pads, frame instructions, call-site metadata, block numbering, allocators/recyclers, and CFG block list.
- Dependencies/integration: depends on LLVM IR, MC, target info, allocators/recyclers, debug metadata, EH personalities, and many codegen classes. It is the integration hub that passes mutate and analyses inspect.
- Risks: this class carries many invariants at once: block numbering vs analysis numbering, property bits vs actual MIR state, delegate/observer callbacks during instruction mutations, and extra side maps keyed by `MachineInstr*` that must be updated when calls are copied/moved/erased. Many APIs assume instruction/block parentage is already established.
- Study notes: read this class as “MIR ownership and side tables.” The most important concepts are property tracking, lifetime ownership via bump allocators/recyclers, call/debug/EH side metadata, and the distinction between structural CFG operations and analysis numbering.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysis.h`
- Purpose: declares the IR-level analysis that creates and owns a `MachineFunction` for a given `Function` under the new pass manager.
- Important symbols: `MachineFunctionAnalysis`, stored `TargetMachine*`, nested `Result` holding `std::unique_ptr<MachineFunction>`, `Result::invalidate`, `run(Function&, FunctionAnalysisManager&)`, and `FreeMachineFunctionPass`.
- Dependencies/integration: bridges IR pass manager to MIR by constructing `MachineFunction` from `Function`; users are told they must explicitly invalidate to release it.
- Risks: the comment makes lifetime explicit: MIR is not automatically discarded unless invalidated; stale `MachineFunction` retention can matter for memory usage and invalid analysis reuse.
- Study notes: this header explains how MIR becomes a pass-manager analysis result rather than an ad hoc side structure.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysisManager.h`
- Purpose: names the machine-level analysis manager type for new-PM MIR analyses.
- Important symbols: extern template for `AnalysisManager<MachineFunction>` and `using MachineFunctionAnalysisManager = AnalysisManager<MachineFunction>;`.
- Dependencies/integration: pure pass-manager plumbing over `llvm/IR/PassManager.h`.
- Risks: none in the header itself; all behavior is inherited from generic pass-manager machinery.
- Study notes: small but foundational typedef used by most new-PM MIR passes in this subset.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionPass.h`
- Purpose: legacy pass-manager adapter for passes that operate on `MachineFunction` while preserving the LLVM IR layer.
- Important symbols: abstract `MachineFunctionPass`, legacy `runOnMachineFunction`, cached property sets `RequiredProperties`, `SetProperties`, `ClearedProperties`, overridden `doInitialization`, `getAnalysisUsage`, `createPrinterPass`, and `runOnFunction`.
- Dependencies/integration: inherits `FunctionPass` but wraps MIR semantics; uses `MachineFunctionProperties` to gate passes and describe postconditions.
- Risks: property caching happens at module initialization, so derived pass implementations should make `getRequiredProperties`/`getSetProperties`/`getClearedProperties` stable; this legacy adapter must also correctly avoid claiming IR mutation.
- Study notes: the key idea is “legacy PM still enters through `FunctionPass`, but the real work is on `MachineFunction` and property bookkeeping.”

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineIDFSSAUpdater.h`
- Purpose: declares an SSA repair/updating utility for MIR using iterated dominance frontiers.
- Important symbols: `MachineIDFSSAUpdater`; internal `BBValueInfo { LiveInValue, LiveOutValue }`; stored refs to `MachineDominatorTree`, `MachineRegisterInfo`, `TargetInstrInfo`, and `VRegAttrs`; worklists/maps `Defines`, `UseBlocks`, `BBInfos`; APIs `addAvailableValue`, `addUseBlock`, `calculate`, `getValueInMiddleOfBlock`.
- Dependencies/integration: depends on dominator tree, register info, target instruction info, and machine basic blocks; intended for transforms that rewrite SSA values across unstructured CFG regions and need inserted PHIs.
- Risks: caller protocol is strict: definitions and use blocks must be registered before `calculate`; correctness depends on accurate dominator info and consistent register attributes for newly created vregs/phis.
- Study notes: conceptually this is MIR’s analogue of IR SSAUpdater/IDF utilities, but explicitly register-centric and target-aware via `TargetInstrInfo`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstr.h`
- Purpose: declares the core MIR instruction class, including operand storage, flags, metadata/memory operands, bundle semantics, debug-info handling, register queries, mutation helpers, and printing.
- Important symbols: `MachineInstr` fields for `MCInstrDesc`, parent block, recycled operand array, `Flags`, `AsmPrinterFlags`, cached `Opcode`, `DebugInstrNum`, and compact `Info` storage for MMOs/symbols/metadata; large enums `CommentFlag`, `MIFlag`, `QueryType`, `MICheckType`; nested `ExtraInfo` trailing-object container; extensive APIs for property queries (`isCall`, `mayLoad`, `isDebugValueLike`, etc.), register-use/def discovery, bundling/unbundling, memref/symbol/metadata management, debug-numbering/substitution support, and destructive edits.
- Dependencies/integration: depends on `MachineOperand`, `MachineMemOperand`, `MCInstrDesc`, debug info, inline asm, target opcode metadata, allocators/recyclers, and `MachineFunction` ownership. This is the main unit manipulated by almost every backend pass.
- Risks: many invariants are manual and performance-sensitive: operand ordering is fixed, bundling flags are partially auto-maintained, extra info has multiple inline/out-of-line representations, and numerous APIs assume parent/function context exists. Debug instructions and debug operand conventions are specialized and easy to misuse. Register queries differ subtly for physical vs virtual registers and for partial defs.
- Study notes: this header is dense because `MachineInstr` is both data model and utility surface. Learn the major axes separately: storage/layout, bundle semantics, debug instruction forms, register analysis helpers, memory-effect queries, and mutation APIs.

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBuilder.h`
- Purpose: provides fluent helpers for constructing and inserting `MachineInstr`s, plus small metadata-preservation and bundling helpers.
- Important symbols: `RegState` bitmask enum and helpers (`getDefRegState`, `hasRegState`, `getRegState`); `MIMetadata` for propagating `DebugLoc`, `PCSections`, MMRA, and deactivation symbol; `MachineInstrBuilder` fluent API with `addReg`, `addDef`, `addUse`, `addImm`, `addFrameIndex`, `addMemOperand`, `setMIFlags`, `copyImplicitOps`, etc.; overloaded `BuildMI` entry points; debug-value-specific `BuildMI` overloads; spill-debug helpers; `MIBundleBuilder`.
- Dependencies/integration: layered directly on `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineOperand`, target register info, GlobalISel utils, and IR metadata.
- Risks: `RegState::_Reserved` exists specifically to catch accidental `true`/`false` misuse; builder correctness still depends on the caller choosing the right insertion point, destination defs, and metadata propagation. Bundle-aware overloads matter when inserting inside bundles.
- Study notes: this is convenience infrastructure, but it encodes LLVM MIR construction idioms. `MIMetadata` is particularly important for preserving non-obvious metadata across instruction rewrites.
