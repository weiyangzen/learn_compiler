## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.cpp`
Purpose: AMDGPU machine pass that merges adjacent/compatible memory ops and rewrites some FLAT/GLOBAL addressing to materialize larger immediate offsets. It targets DS, scalar memory, buffer/tbuffer, image, flat/global loads/stores.

Important symbols/configuration:
- `InstClassEnum` groups mergeable instruction families; `GLOBAL_LOAD/GLOBAL_STORE` are synthetic common classes, not direct `CombineInfo` classes.
- `CombineInfo` captures one candidate instruction: opcode-derived class, width, element size, offsets/dmask, addressing operands, cache policy (`CPol`), and order. `setMI` is the central decoder from `MachineInstr`.
- `AddressRegs`, `getRegs`, `getInstClass`, `getInstSubclass`, `getOpcodeWidth` encode opcode-family metadata.
- `offsetsCanBeCombined`, `dmasksCanBeCombined`, `widthsFit`, `getNewOpcode`, `getSubRegIdxs`, `getTargetRegisterClass` implement legality and merged-op selection.
- Merge emitters are split by family: `mergeRead2Pair`, `mergeWrite2Pair`, `mergeSMemLoadImmPair`, `mergeBuffer*`, `mergeTBuffer*`, `mergeFlat*`, `mergeImagePair`.
- `promoteConstantOffsetToImm` and helpers (`processBaseWithConstOffset*`, `computeBase`, `updateBaseAndOffset`, `updateAsyncLDSAddress`) try to reuse nearby base computations so FLAT/GLOBAL instructions can use legal immediate offsets.
- Legacy and new-PM entrypoints: `SILoadStoreOptimizerLegacy`, `SILoadStoreOptimizerPass::run`.

Dependencies:
- Core LLVM codegen APIs: `MachineFunction`, `MachineInstr`, `MachineMemOperand`, `MachineRegisterInfo`, `AliasAnalysis`.
- AMDGPU target interfaces: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, opcode/operand metadata from `AMDGPU` helpers.

Integration role:
- Runs on machine SSA (`getRequiredProperties().setIsSSA()`).
- Uses alias analysis and register-dependence checks to determine whether candidate instructions can be hoisted/sunk across intervening instructions.
- Preserves CFG only; mutates memory ops, register copies, and live virtual registers.

Risks:
- Merge legality is heavily opcode-specific; adding new opcodes or operand layouts requires updating multiple dispatch tables (`getInstClass`, `getRegs`, `getNewOpcode`, width logic).
- `promoteConstantOffsetToImm` depends on recognizing specific address-construction patterns (`REG_SEQUENCE` + `V_ADD_CO/V_ADDC`, or `V_ADD_U64_e64`); alternative patterns are silently ignored.
- DS/ST64 rebasing and async LDS-address correction are subtle; regressions would likely appear as wrong addressing rather than verifier failures.
- The pass mutates register classes and inserts copies/`REG_SEQUENCE`; wrong subreg handling would break wide-load/store decomposition.

Study notes:
- The file’s structure is: classify/decode instruction, test merge legality, emit merged instruction, then block-level collection/optimization loop.
- `collectMergeableInsts` first tries address-immediate promotion, then groups instructions by same-base-address before offset sorting.
- `checkAndPrepareMerge` is the key pre-merge gate: same subclass, widths/offsets/dmasks legal, and motion across intervening instructions safe.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.h`
Purpose: public declaration for the new-pass-manager wrapper around the load/store optimizer.

Important symbols/configuration:
- `SILoadStoreOptimizerPass : OptionalPassInfoMixin<...>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getRequiredProperties()` requires machine SSA.

Dependencies:
- Only includes `llvm/CodeGen/MachinePassManager.h`; implementation details stay in the `.cpp`.

Integration role:
- New PM entrypoint for the optimizer implemented in `SILoadStoreOptimizer.cpp`.

Risks:
- Header is minimal; behavioral changes belong in the `.cpp`. Any pass-pipeline assumptions must stay synchronized with `getRequiredProperties()`.

Study notes:
- This file is purely API surface for pass registration/use.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerControlFlow.cpp`
Purpose: lowers AMDGPU pseudo control-flow machine instructions (`SI_IF`, `SI_ELSE`, `SI_END_CF`, loop/break pseudos) into explicit EXEC-mask manipulation and scalar branches.

Important symbols/configuration:
- Hidden option `amdgpu-remove-redundant-endcf` controls `EnableOptimizeEndCf`.
- `SILowerControlFlow` owns lowering state: `LIS`, `LV`, dominator/postdominator trees, `LoweredEndCf`, `LoweredIf`, `KillBlocks`, `RecomputeRegs`, lane-mask constants `LMC`.
- Main lowering methods: `emitIf`, `emitElse`, `emitIfBreak`, `emitLoop`, `emitEndCf`.
- Cleanup/analysis helpers: `hasKill`, `isSimpleIf`, `skipIgnoreExecInstsTrivialSucc`, `skipToUncondBrOrEnd`, `combineMasks`, `findMaskOperands`, `removeMBBifRedundant`, `optimizeEndCf`.
- `process` dispatches pseudo opcodes and then opportunistically folds adjacent mask operations.

Dependencies:
- AMDGPU lane-mask op selection via `AMDGPULaneMaskUtils` / `LaneMaskConstants`.
- Optional liveness/interval analyses are updated incrementally when available.
- Uses dominator/postdominator trees when splitting/removing blocks.

Integration role:
- Converts wave-level control flow into explicit EXEC updates expected by later codegen.
- Attempts to preserve `LiveIntervals`, `LiveVariables`, dominator trees, postdominator trees, slot indexes, and block frequency info.
- Handles special cases for kill/demote semantics so some IF simplifications are disabled when unsafe.

Risks:
- EXEC/SCC liveness is delicate; the pass manually updates or recomputes intervals for touched regs.
- `optimizeEndCf` removes restore operations only for a constrained pattern; mistakes here would silently mis-handle saved EXEC masks.
- Block splitting/removal updates CFG analyses in-place; stale analyses would be hard to diagnose.
- Correctness depends on the assumption that pseudo-CF semantics map cleanly to lane-mask operations for the active wave model.

Study notes:
- The emitted patterns mirror the comment block at the top; read `emitIf` and `emitElse` first.
- `combineMasks` is a local peephole that flattens nested `S_AND`/`S_OR` with EXEC-like operands.
- `KillBlocks` is precomputed to prevent unsafe “simple if” lowering when kill/demote can affect control-flow semantics.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerControlFlow.h`
Purpose: declaration of the new-pass-manager wrapper for control-flow lowering.

Important symbols/configuration:
- `SILowerControlFlowPass`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.

Dependencies:
- Only `MachinePassManager.h`.

Integration role:
- Pass entrypoint used by the new machine pass pipeline.

Risks:
- No explicit required/cleared properties are declared here, so pipeline expectations live in the implementation.

Study notes:
- Minimal header; all interesting semantics are in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.cpp`
Purpose: lowers machine-level `vreg_1` i1 values crossing basic blocks into scalar lane-mask registers and mask-merging operations. It also handles copies between i1, lane masks, and vector regs.

Important symbols/configuration:
- `Vreg1LoweringHelper` derives from `AMDGPU::PhiLoweringHelper` and implements SelectionDAG-specific lowering hooks.
- `PhiIncomingAnalysis` analyzes which phi incomings can be used directly versus merged with prior lane masks.
- `LoopFinder` detects loop shapes requiring conservative SSA-updater-based mask merging.
- `lowerCopiesFromI1`, `lowerPhis`, `lowerCopiesToI1` are the three main phases.
- Helper APIs: `insertUndefLaneMask`, `createLaneMaskReg`, `buildMergeLaneMasks`, `getSaluInsertionAtEnd`, `isConstantLaneMask`.
- `runFixI1Copies` skips GlobalISel-selected functions (`MF.getProperties().hasSelected()`).

Dependencies:
- Dominator and postdominator trees are required.
- Uses `MachineIDFSSAUpdater` / `MachineSSAUpdater` style infrastructure to synthesize merged lane-mask SSA.
- AMDGPU lane-mask constants and register-class knowledge drive instruction selection.

Integration role:
- Bridges CFG-crossing i1 semantics into the wave-mask representation expected by AMDGPU backend passes.
- Handles PHIs before other defs because phi lowering can eliminate later copy work.
- New PM and legacy pass wrappers are provided.

Risks:
- Loop handling is intentionally conservative and explicitly admits irreducible-cycle limitations.
- `buildMergeLaneMasks` contains constant-folding and EXEC-masking shortcuts; bugs here can invert or over-approximate active lanes.
- The pass changes register classes in-place from `VReg_1RegClass` to wave-mask SGPR classes; downstream code must already tolerate that representation.
- Comments note this is SelectionDAG-only; applying the same assumptions elsewhere would be wrong.

Study notes:
- The key conceptual split is “source-like phi incoming” versus “needs merge with previous wave state”.
- `LoopFinder` is worth reading carefully; it explains why generic LoopInfo is insufficient for this CFG-sensitive lane-mask problem.
- The only original i1-def/use opcodes assumed here are `COPY`, `PHI`, and `IMPLICIT_DEF`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.h`
Purpose: interface for reusable lane-mask phi lowering utilities plus the new-pass-manager declaration for `SILowerI1Copies`.

Important symbols/configuration:
- `AMDGPU::Incoming` models one phi incoming: source reg, block, optionally merged `UpdatedReg`.
- `createLaneMaskReg`.
- `AMDGPU::PhiLoweringHelper` abstract base class encapsulating common lane-mask phi lowering algorithm, with virtual hooks for frontend-specific behavior.
- Utilities: `lowerPhis`, `isConstantLaneMask`, `getSaluInsertionAtEnd`, register-attribute initialization, `isLaneMaskReg`.
- Pure virtual hooks: `markAsLaneMask`, `getCandidatesForLowering`, `collectIncomingValuesFromPhi`, `replaceDstReg`, `buildMergeLaneMasks`, `constrainAsLaneMask`.

Dependencies:
- Includes AMDGPU lane-mask utils, subtarget info, machine CFG/register headers, `MachineSSAUpdater`.

Integration role:
- Shared infrastructure used by the `.cpp` helper to lower divergent i1 PHIs/copies.

Risks:
- The abstraction assumes wave-sized SGPR masks are the target representation.
- `LaneMaskRegAttrs` must be initialized correctly before creating replacement virtual registers.

Study notes:
- This header carries most of the algorithmic API contract; the `.cpp` provides one concrete implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.cpp`
Purpose: replaces/augments generic prolog/epilog handling for AMDGPU SGPR spills, preferring spill-to-VGPR-lane strategies and handling CSR SGPR spills.

Important symbols/configuration:
- Hidden option `amdgpu-num-vgprs-for-wwm-alloc` limits reserved VGPRs for whole-wave allocation.
- `SILowerSGPRSpills` stores `TRI`, `TII`, optional `LIS`/`SlotIndexes`, dominator tree, and `MachineCycleInfo`.
- Save/restore discovery: `calculateSaveRestoreBlocks`.
- CSR insertion helpers: `insertCSRSaves`, `insertCSRRestores`, `updateLiveness`.
- SGPR spill lowering logic in `run` calls `SIMachineFunctionInfo::allocateSGPRSpillToVGPRLane` and `SIRegisterInfo::eliminateSGPRToVGPRSpillFrameIndex`.
- `updateLaneVGPRDomInstr` tracks where to insert `IMPLICIT_DEF` for virtual lane VGPRs so defs dominate all uses.
- `determineRegsForWWMAllocation` reserves physical VGPRs for whole-wave spill/copy support.
- `getCycleDomBB` adjusts insertion points when a dominating spill sits inside a cycle.

Dependencies:
- Strongly coupled to `SIMachineFunctionInfo`, `SIRegisterInfo`, `SIFrameLowering`, `SISpillUtils`, machine cycle analysis, dominator info, live intervals, slot indexes.
- Uses frame-info save/restore points and stack object metadata.

Integration role:
- Runs after spill pseudo creation but before final frame-offset finalization.
- Can eliminate SGPR spill stack objects by remapping them into VGPR lanes.
- Updates reserved-register policy for later WWM-aware VGPR allocation.

Risks:
- File comments explicitly state the pass must never create new SGPR virtual registers.
- Correctness depends on dominance of inserted `IMPLICIT_DEF`s for lane VGPRs, especially in unstructured CFG / cycles.
- Mixing CSR spills, virtual VGPR-lane spills, and later PEI/stack-slot-coloring requires consistent bookkeeping; stale frame-index mappings would be dangerous.
- The new-PM wrapper returns `PreservedAnalyses::all()` unconditionally even though the pass mutates MIR; that is visible here and worth verifying against pipeline expectations.

Study notes:
- The main decision split is CSR SGPR spill to physical VGPR lane versus ordinary SGPR spill to virtual VGPR lane.
- `run` contains most integration logic; helper functions mostly manage save/restore placement and dominance-safe setup.
- The pass also adjusts the reserved SGPR used for EXEC copies depending on whether virtual VGPR-lane spills were created.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.h`
Purpose: declaration of the new-pass-manager wrapper for SGPR spill lowering.

Important symbols/configuration:
- `SILowerSGPRSpillsPass`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getClearedProperties()` clears `IsSSA` and `NoVRegs`, because the pass introduces new virtual VGPRs.

Dependencies:
- Only `MachinePassManager.h`.

Integration role:
- Declares the pass’s key pipeline contract: it can break SSA/no-vreg invariants.

Risks:
- Any pipeline using this pass must tolerate new virtual registers after it runs.

Study notes:
- The header mirrors an important fact from the `.cpp`: SGPR-spill lowering is not a pure cleanup pass; it changes machine-function properties.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.cpp`
Purpose: lowers post-regalloc `WWM_COPY` pseudos back to `COPY`, surrounding them with EXEC save/restore so the copy executes in whole-wave mode.

Important symbols/configuration:
- `SILowerWWMCopies` holds optional `LiveIntervals`, `SlotIndexes`, and `VirtRegMap`.
- `isSCCLiveAtMI` queries SCC liveness from `LiveIntervals`; if unavailable, it conservatively assumes SCC is live.
- `addToWWMSpills` records physical VGPRs used by WWM copies into `SIMachineFunctionInfo` so full-lane state is preserved in prolog/epilog.
- `run` scans for `AMDGPU::WWM_COPY`, emits `insertScratchExecCopy` / `restoreExec`, then rewrites opcode to `AMDGPU::COPY`.

Dependencies:
- AMDGPU target info plus `SIMachineFunctionInfo`.
- Optional `VirtRegMap` is used to discover the allocated physical VGPR behind a virtual destination.
- Optional `SlotIndexes`/`LiveIntervals` support exact insertion/liveness handling.

Integration role:
- Post-regalloc cleanup/expansion for WWM semantics.
- Couples with WWM spill support in `SIMachineFunctionInfo` and SGPR spill infrastructure.

Risks:
- `addToWWMSpills` contains a visible `FIXME: VRM may be null here` but dereferences `VRM` unconditionally for virtual regs.
- The pass assumes `WWM_COPY` is always a VGPR copy (`assert(TII->isVGPRCopy(MI))`).
- SCC liveness fallback is conservative, so missing LIS may over-preserve but should avoid miscompile.

Study notes:
- The pass is intentionally narrow: it does not optimize across adjacent `WWM_COPY`s, and the TODO explicitly mentions that.
- Its core effect is not the opcode rewrite but the EXEC-mask manipulation inserted around the copy.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.h`
Purpose: declaration of the new-pass-manager wrapper for WWM copy lowering.

Important symbols/configuration:
- `SILowerWWMCopiesPass`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.

Dependencies:
- Only `MachinePassManager.h`.

Integration role:
- Exposes the pass to the machine pass pipeline.

Risks:
- No properties/preservation details in the header; behavior is entirely in the implementation.

Study notes:
- Minimal pass shell.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineFunctionInfo.cpp`
Purpose: implementation of AMDGPU machine-function-level state and policies: argument/register assignments, occupancy/resource attributes, spill bookkeeping, WWM support, MIR YAML serialization, and register-allocation side metadata.

Important symbols/configuration:
- Global hidden option `amdgpu-mfma-vgpr-form` initializes static `SIMachineFunctionInfo::MFMAVGPRForm`.
- Constructor populates execution/resource state from `Function` attributes and `GCNSubtarget`: workgroup/workitem IDs, implicit args, flat scratch, AGPR allocation hints, dynamic VGPR block size, occupancy, entry/non-entry calling-convention behavior, special registers like `FrameOffsetReg`, `StackPtrOffsetReg`, `ScratchRSrcReg`.
- Argument register allocators: `addPrivateSegmentBuffer`, `addDispatchPtr`, `addQueuePtr`, `addKernargSegmentPtr`, `addDispatchID`, `addFlatScratchInit`, `addPrivateSegmentSize`, `addImplicitBufferPtr`, `addLDSKernelId`, `addPreloadedKernArg`.
- WWM / spill state: `allocateWWMSpill`, `splitWWMSpillRegisters`, `shiftWwmVGPRsToLowestRange`.
- SGPR spill-to-VGPR/AGPR allocation: `allocateVirtualVGPRForSGPRSpills`, `allocatePhysicalVGPRForSGPRSpills`, `allocateSGPRSpillToVGPRLane`, `allocateVGPRSpillToAGPR`, `removeDeadFrameIndices`, `getScavengeFI`.
- Register numbering helpers: `getNextUserSGPR`, `getNextSystemSGPR`.
- Virtual-register flag hooks: `MRI_NoteNewVirtualRegister`, `MRI_NoteCloneVirtualRegister`.
- MIR/YAML support: `yaml::SIMachineFunctionInfo` conversion, `convertArgumentInfo`, `initializeBaseYamlFields`.

Dependencies:
- Heavy coupling to `GCNSubtarget`, `SIRegisterInfo`, `SITargetLowering`, machine frame/register info, MIR parser/YAML support, AMDGPU IR attribute helpers.
- Many policies derive directly from calling convention and subtarget feature checks.

Integration role:
- Central per-function state object consulted and mutated by many AMDGPU passes, especially spill lowering and WWM handling.
- Encodes both frontend-derived ABI/resource information and backend-generated spill/reservation metadata.
- Supports MIR round-trip via YAML serialization/deserialization.

Risks:
- This file mixes many concerns: ABI argument mapping, occupancy/resource tracking, spill allocation, MIR parsing. Cross-feature interactions can be subtle.
- Several behaviors are conditional on entry-vs-non-entry, calling convention, flat scratch mode, chain-call semantics, and shader stage; these branches are easy to regress.
- Spill bookkeeping mutates frame indices and reserved-register sets; downstream passes depend on those tables staying consistent.
- Some allocation methods return partial success/failure and update multiple side tables (`SpillVGPRs`, `WWMReservedRegs`, live-ins), so error handling paths deserve close review.

Study notes:
- For backend pipeline study, the most relevant parts here are spill/WWM helpers used by `SILowerSGPRSpills` and `SILowerWWMCopies`.
- For ABI/resource study, the constructor and `add*` methods show how SGPR system/user inputs are assigned.
- YAML helpers show which fields are considered stable machine-function state for MIR serialization.
