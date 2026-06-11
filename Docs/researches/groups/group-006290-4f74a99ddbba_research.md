## `sources/llvm-project/llvm/lib/CodeGen/MachineCopyPropagation.cpp`
- Purpose: post-register-allocation MIR optimization pass that forwards `COPY` sources into later uses, backward-propagates some copy defs, removes redundant copies, and optionally folds spill/reload copy chains.
- Important symbols/configuration: `isCopyInstr`; `CopyTracker` state over reg units; `forwardUses`, `propagateDefs`, `forwardCopyPropagateBlock`, `backwardCopyPropagateBlock`, `eliminateSpillageCopies`; stats `NumDeletes`, `NumCopyForwards`, `NumCopyBackwardPropagated`; debug counter `machine-cp-fwd`; hidden flags `mcp-use-is-copy-instr` and `enable-spill-copy-elim`.
- Dependencies: heavily uses `TargetInstrInfo`, `TargetRegisterInfo`, `MachineRegisterInfo`, reg masks, reg units, and debug-user update hooks like `MRI->updateDbgUsersToReg`.
- Integration role: runs as both legacy and new-PM machine pass; requires `NoVRegs`, preserves CFG, and is designed for physical-register MIR after RA.
- Risks: correctness depends on subtle handling of subregisters, regmasks, early-clobbers, implicit/tied operands, reserved/constant physregs, kill/undef flags, and debug users. The spill-chain rewrite is conservative and easy to invalidate if tracker state misses an aliasing/clobber case.
- Study notes: read the pass in three layers: copy classification, `CopyTracker` invalidation rules, then the three transforms. The comments around `clobberRegUnit` and spill-chain properties explain most non-obvious invariants.

## `sources/llvm-project/llvm/lib/CodeGen/MachineCycleAnalysis.cpp`
- Purpose: instantiates and exposes machine-level cycle analysis (`GenericCycleInfo<MachineSSAContext>`) plus printer passes.
- Important symbols/configuration: explicit template instantiations for `GenericCycleInfo`/`GenericCycle`; `MachineCycleInfoWrapperPass`; `MachineCycleAnalysis`; `MachineCycleInfoPrinterLegacy`; helper `isCycleInvariant`.
- Dependencies: `MachineSSAContext`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, and pass registration macros.
- Integration role: analysis pass for both legacy and new pass managers; invalidation treats CFG preservation as sufficient to keep results.
- Risks: `isCycleInvariant` is intentionally conservative around physical registers, live-ins at cycle entries, and virtual-register defs inside the cycle. Consumers should not assume it proves motion legality beyond these checks.
- Study notes: the file is mostly pass plumbing; the core behavior to inspect is `isCycleInvariant`, which encodes the practical hoistability test over MIR operands.

## `sources/llvm-project/llvm/lib/CodeGen/MachineDebugify.cpp`
- Purpose: attaches synthetic machine-level debug locations and `DBG_VALUE` instructions to stress debug-info preservation in CodeGen.
- Important symbols/configuration: `applyDebugifyMetadataToMachineFunction`; module pass `DebugifyMachineModule`; named metadata key `llvm.mir.debugify`; uses `TargetOpcode::DBG_VALUE`.
- Dependencies: IR-level debugify output must already exist (`DISubprogram`, `DbgVariableRecord`s). Uses `MachineInstrBuilder`, `MachineModuleInfo`, `TargetInstrInfo`, and `applyDebugifyMetadata`.
- Integration role: legacy `ModulePass` that walks IR functions, finds their `MachineFunction`s, stamps every `MachineInstr` with synthetic line info, and appends synthetic machine debug values.
- Risks: variable-to-register matching is deliberately approximate; DBG_VALUE insertion skips terminators and treats PHIs specially; repeated runs require stripping existing `llvm.mir.debugify` first.
- Study notes: the pass is intentionally synthetic, not semantically faithful. The main mechanism is “one line per MI” plus “one DBG_VALUE per def, else immediate constant”.

## `sources/llvm-project/llvm/lib/CodeGen/MachineDomTreeUpdater.cpp`
- Purpose: machine-level specialization glue for the generic dominator/post-dominator tree updater and deferred basic-block deletion.
- Important symbols/configuration: explicit `GenericDomTreeUpdater` template instantiations; `MachineDomTreeUpdater::forceFlushDeletedBB`, `deleteBB`, `validateDeleteBB`.
- Dependencies: `GenericDomTreeUpdaterImpl`, `MachineDominatorTree`, `MachinePostDominatorTree`, `MachineBasicBlock`.
- Integration role: provides the MIR-side API for CFG mutation code that wants eager or lazy DT/PDT maintenance.
- Risks: lazy mode requires blocks pending deletion to remain valid until flush; `validateDeleteBB` only asserts nullness and empty predecessor list, so callers must ensure broader CFG/update correctness.
- Study notes: the main semantic point is separation between analysis updates and actual `MachineBasicBlock` erasure because DT/PDT update routines cannot tolerate deleted nodes mid-update.

## `sources/llvm-project/llvm/lib/CodeGen/MachineDominanceFrontier.cpp`
- Purpose: constructs machine-level dominance frontiers and exposes them through legacy and new-PM analyses.
- Important symbols/configuration: template instantiation `DominanceFrontierBase<MachineBasicBlock, false>`; `MachineDominanceFrontierWrapperPass`; `MachineDominanceFrontierAnalysis`.
- Dependencies: `MachineDominatorTreeWrapperPass`/`MachineDominatorTreeAnalysis`, pass registration, `CFGAnalyses` invalidation checks.
- Integration role: analysis-only component feeding MIR clients that need dominance-frontier information.
- Risks: correctness is entirely downstream of machine dominator-tree validity; invalidation is CFG-based, so passes mutating CFG without preserving it must invalidate this.
- Study notes: this file is pure analysis plumbing; the actual frontier algorithm lives in shared LLVM dominance-frontier infrastructure.

## `sources/llvm-project/llvm/lib/CodeGen/MachineDominators.cpp`
- Purpose: provides machine dominator-tree construction, verification toggle, printer pass support, and legacy/new-PM wrappers.
- Important symbols/configuration: global `VerifyMachineDomInfo` plus hidden CLI flag `verify-machine-dom-info`; template instantiations for `DomTreeNodeBase`, `DominatorTreeBase`, and `DomTreeBuilder` helpers; `MachineDominatorTreeAnalysis`; `MachineDominatorTreeWrapperPass`.
- Dependencies: generic dom-tree construction utilities, `MachineFunction`, pass manager APIs.
- Integration role: foundational CFG analysis for MIR; many later passes depend on it directly or indirectly.
- Risks: empty machine functions are only accepted when ISel failed; verification is optional except in `EXPENSIVE_CHECKS`; stale CFG updates will poison many downstream analyses.
- Study notes: most logic is infrastructure binding. The useful details are the verification flag behavior and the broad set of exported `DomTreeBuilder` operations for incremental updates.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFrameInfo.cpp`
- Purpose: owns machine stack-frame object bookkeeping, alignment policy, pristine-register computation, stack-size estimation, call-frame sizing, and textual dumping.
- Important symbols/configuration: `ensureMaxAlignment`; `clampStackAlignment`; object creators `CreateStackObject`, `CreateSpillStackObject`, `CreateVariableSizedObject`, `CreateFixedObject`, `CreateFixedSpillStackObject`; `getPristineRegs`; `estimateStackSize`; `computeMaxCallFrameSize`.
- Dependencies: `MachineFunction`, `MachineRegisterInfo`, target frame lowering/register info/instr info, `BitVector`, debug printing.
- Integration role: central mutable frame model used through lowering, register allocation, PEI, and MIR printing.
- Risks: alignment behavior changes based on `StackRealignable`/`ForcedRealign`; `estimateStackSize` is explicitly coupled to PEI offset computation and can drift if one side changes; only default-stack objects are counted there.
- Study notes: fixed objects use negative indices and derive alignment from SP offset; the pristine-register calculation depends on callee-saved info already being finalized.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunction.cpp`
- Purpose: core implementation of `MachineFunction`, plus embedded support for jump tables, constant pools, EH landing pads, call-site metadata, debug-instr references, MIR allocation/recycling, printing, and CFG viewing.
- Important symbols/configuration: hidden CLI `align-all-functions`; `MachineFunction::init`, `clear`, `RenumberBlocks`, `estimateFunctionSizeInBytes`, `assignBeginEndSections`; allocators for `MachineInstr`, `MachineBasicBlock`, `MachineMemOperand`; debug-instr-ref machinery `finalizeDebugInstrRefs`, `salvageCopySSA`; jump-table and constant-pool helpers; `needsFrameMoves`.
- Dependencies: broad integration with IR metadata/attributes, `TargetMachine`, `TargetSubtargetInfo`, frame lowering, register info, EH personalities, `LiveDebugValues`, `MCContext`, `MachineModuleInfo`.
- Integration role: this is the owning container and allocator for essentially all MIR state; nearly every CodeGen pass depends on its invariants.
- Risks: heavy manual lifetime management via bump allocators and recycler pools; many side tables must stay synchronized with MI mutation (`CallSitesInfo`, `CalledGlobalsInfo`, jump tables, debug substitutions). Visible bug risk: `MachineJumpTableInfo::ReplaceMBBInJumpTables` computes `MadeChange` but never updates it from `ReplaceMBBInJumpTable`, so it always returns `false`.
- Study notes: read in slices. `init` explains function-level policy setup; `clear` explains memory ownership; the debug-instr-ref path is the densest logic; jump-table/constant-pool code is self-contained utility code.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionAnalysis.cpp`
- Purpose: new-pass-manager analysis that creates and owns a `MachineFunction` for an IR `Function`, plus a cleanup pass that frees it.
- Important symbols/configuration: `MachineFunctionAnalysis::run`; nested `Result` wrapper with custom invalidation; `FreeMachineFunctionPass`.
- Dependencies: `MachineModuleInfo`, `TargetMachine`, `TargetSubtargetInfo`, IR `Function`.
- Integration role: bridge from IR pass pipelines into MIR construction under the new PM; initializes target-specific `MachineFunctionInfo` and invokes the target MRI callback.
- Risks: relies on `MachineModuleAnalysis` being cached through the module proxy; invalidation is intentionally sticky unless explicitly cleared, so pipeline authors must run `FreeMachineFunctionPass` or clear the analysis when done.
- Study notes: this file is small but important for ownership semantics: `MachineFunction` is analysis state, not a transient local.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionPass.cpp`
- Purpose: shared `MachineFunctionPass` driver logic for legacy PM machine passes, including property checks, size-change remarks, dropped-variable stats, and `--print-changed` support.
- Important symbols/configuration: hidden CLI `dropped-variable-stats-mir`; `runOnFunction`; preserved-analysis list in `getAnalysisUsage`; machine-function property enforcement via `RequiredProperties`, `ClearedProperties`, `SetProperties`.
- Dependencies: `MachineModuleInfo`, many preserved IR analyses, optimization remark emitters, dropped-variable stats tooling, print/diff infrastructure.
- Integration role: standard entrypoint used by legacy MIR passes to fetch/create `MachineFunction`, enforce invariants, run pass logic, and maintain pass-manager bookkeeping.
- Risks: property misuse surfaces as debug-only failures; changed-printing serializes whole MIR and can be expensive; size remarks depend on instruction counts only, not semantic/code-size reality.
- Study notes: the most useful part is the contract around machine-function properties and the unusual fact that MIR passes explicitly preserve many IR analyses because LLVM IR CFG is separate from MachineBasicBlock CFG.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionPrinterPass.cpp`
- Purpose: legacy MIR printer pass that dumps a `MachineFunction`, optionally with `SlotIndexes`.
- Important symbols/configuration: local `MachineFunctionPrinterPass`; `createMachineFunctionPrinterPass`; pass ID `machineinstr-printer`.
- Dependencies: `MachineFunction`, `MachineFunctionPass`, `SlotIndexesWrapperPass`, print-list filtering.
- Integration role: debugging/inspection utility used by pass pipelines and `MachineFunctionPass::createPrinterPass`.
- Risks: output depends on `isFunctionInPrintList`; no transformation behavior, but debug output volume can be large.
- Study notes: very thin pass; the only nontrivial detail is opportunistic inclusion of slot indexes when available.

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionSplitter.cpp`
- Purpose: profile-guided MIR transformation that marks cold blocks into separate basic-block sections so the cold part of a function can be laid out into `.text.unlikely.*`.
- Important symbols/configuration: hidden CLIs `mfs-psi-cutoff`, `mfs-count-threshold`, `mfs-split-ehcode`; helpers `setDescendantEHBlocksCold`, `finishAdjustingBasicBlocksAndLandingPads`, `isColdBlock`; pass `MachineFunctionSplitter`.
- Dependencies: `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`, EH utilities, basic-block-sections utilities/profile reader, `TargetInstrInfo`.
- Integration role: late layout-oriented optimization using basic-block section IDs, block renumbering, branch-fixup sorting, and landing-pad offset adjustment.
- Risks: behavior diverges for instrumentation vs sample profiles; it skips when `-basic-block-sections=all` or target says splitting is unsafe; EH splitting has special all-or-nothing logic for landing pads unless forced by `mfs-split-ehcode`.
- Study notes: section marking is simple; the key is the gating logic around profile quality and target safety. `finishAdjustingBasicBlocksAndLandingPads` is the final layout/CFG repair step.

## `sources/llvm-project/llvm/lib/CodeGen/MachineIDFSSAUpdater.cpp`
- Purpose: machine-level SSA repair utility that uses iterated dominance frontiers to place PHIs and compute reaching values more efficiently than incremental SSA updating.
- Important symbols/configuration: local `MachineIDFCalculator` template aliases; `computeLiveInBlocks`; `MachineIDFSSAUpdater::createInst`, `computeValue`, `calculate`, `getValueInMiddleOfBlock`.
- Dependencies: `IteratedDominanceFrontier`, `MachineDominatorTree`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetOpcode`.
- Integration role: helper utility for MIR transforms that gather defs/uses up front, call `calculate()`, then query/insert repaired SSA values.
- Risks: caller must register all defs/uses before `calculate`; `computeValue` assumes dominance reachability and can synthesize `IMPLICIT_DEF` when no dominating value exists; comments note map bucket reservation to avoid growth invalidating references.
- Study notes: the updater’s model is block-granular, not per-instruction SSA placement. Read `calculate()` first, then `computeValue()` to understand how PHIs and fallback defs are materialized.
