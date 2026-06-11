## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.cpp`
Purpose: AMDGPU machine-level peephole/folding pass that propagates copy-like defs, immediates, frame indices, globals, and some AGPR/VGPR reshapes into users after instruction selection. It also performs localized simplifications such as constant folding, clamp/omod sinking, `REG_SEQUENCE` folding, AGPR-PHI/load rewrites, and some opcode morphing to make folds legal.

Important symbols/configuration:
- `FoldableDef`: tagged carrier for a foldable source (`MachineOperand*`, immediate, or frame index), plus original def MI, source register class, and accumulated subreg path. `isOperandLegal` delegates legality to `SIInstrInfo`.
- `FoldCandidate`: deferred mutation record for one use operand, including commutation/shrink metadata.
- `SIFoldOperandsImpl::run`: main block walk; tracks `m0` redundancy, invokes all fold helpers, and preserves CFG only.
- Key helpers: `frameIndexMayFold`, `tryFoldImmWithOpSel`, `updateOperand`, `tryAddToFoldList`, `foldOperand`, `tryConstantFoldOp`, `tryFoldCndMask`, `tryFoldClamp`, `tryFoldOMod`, `tryFoldRegSequence`, `tryFoldPhiAGPR`, `tryFoldLoad`, `tryOptimizeAGPRPhis`.
- Legacy and new PM entry points both require SSA machine functions.

Dependencies:
- Heavy use of `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `GCNSubtarget`, `MachineRegisterInfo`, and AMDGPU opcode/operand naming helpers.
- Relies on liveness queries (`computeRegisterLiveness`), register-class/subreg composition, EXEC-sensitivity checks, and instruction descriptor metadata (`TSFlags`, operand types, named operands).

Integration role:
- Sits late enough to see selected AMDGPU machine ops and exact operand constraints, but before later cleanup can benefit from reduced copies and constantized operands.
- Bridges gaps left by earlier generic/regbank selection phases, especially SGPR/VGPR/AGPR movement, packed-op inline constants, scratch/frame-index addressing, and VOP2/VOP3 encoding choices.

Risks:
- Many transforms are legality-sensitive and mutate opcodes/descriptors speculatively, then revert; bugs here can silently violate operand class, constant-bus, liveness, or EXEC semantics.
- Recursion through `REG_SEQUENCE` uses and deferred copy replacement is complex; iterator/use invalidation is explicitly worked around.
- Several TODO/FIXME notes mark known incompleteness: subreg compose support, temporary `MachineOperand` legality checks, heuristic quality for frame indices, avoiding dummy `IMPLICIT_DEF` replacements, and gfx-specific hacks around 16-bit SGPR handling.

Study notes:
- Read `FoldableDef`/`updateOperand` first; they define the pass’s core value model and mutation rules.
- Then follow `foldOperand` and `tryAddToFoldList` to see how special cases are layered before ordinary folding.
- The AGPR-related helpers (`foldCopyToAGPRRegSequence`, `tryFoldPhiAGPR`, `tryFoldLoad`, `tryOptimizeAGPRPhis`) are a distinct subtheme for matrix/accumulator hardware support.
- `tryConstantFoldOp`, `tryFoldClamp`, and `tryFoldOMod` show post-isel algebraic cleanup tightly coupled to AMDGPU encoding rules.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.h`
Purpose: public declaration of the new-pass-manager wrapper for the AMDGPU SI operand-folding pass.

Important symbols/configuration:
- `llvm::SIFoldOperandsPass : OptionalPassInfoMixin<SIFoldOperandsPass>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getRequiredProperties()` requires `MachineFunctionProperties().setIsSSA()`.

Dependencies:
- Only includes `llvm/CodeGen/MachinePassManager.h`; implementation details live in the `.cpp`.

Integration role:
- Exposes the pass to LLVM’s machine pass pipeline under the new PM; the SSA requirement matches the implementation’s reliance on single virtual-register defs and fold-through-copy logic.

Risks:
- Header is minimal; behavioral constraints are implicit. Any pipeline misuse mainly comes from running it on non-SSA machine IR.

Study notes:
- Use this header only as the pass registration surface; all meaningful logic is in `SIFoldOperands.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.cpp`
Purpose: forms soft memory clauses for adjacent VMEM or SMEM load sequences when XNACK is enabled by artificially extending pointer live ranges across the clause. It prevents an in-clause load result from reusing/clobbering a pointer needed by later loads in the same clause.

Important symbols/configuration:
- Hidden option `amdgpu-max-memory-clause` defaults to `15`, matching hardware clause-counter limits.
- `SIFormMemoryClausesImpl` keeps subtarget/reginfo/LIS state and tracks occupancy limits (`LastRecordedOccupancy`, `MaxVGPRs`, `MaxSGPRs`).
- Classification helpers: `isVMEMClauseInst`, `isSMEMClauseInst`, `isValidClauseInst`.
- Core logic: `canBundle` checks def/use conflicts and tied/FI/physical hazards; `checkPressure` uses `GCNDownwardRPTracker`; `collectRegUses`/`processRegUses` accumulate lane-aware use/def maps.
- `run` scans blocks, grows candidate clauses, inserts `AMDGPU::KILL` after multi-instruction clauses, updates occupancy limits, and rebuilds affected live intervals.

Dependencies:
- Requires `LiveIntervals`, `SlotIndexes`, `GCNDownwardRPTracker`, `SIMachineFunctionInfo`, AMDGPU instruction classifiers (`isVMEM`, `isSMRD`, `isAtomic`), and register lane-mask utilities from `SIRegisterInfo`.
- Legacy PM pass explicitly requires `LiveIntervalsWrapperPass`; new PM fetches `LiveIntervalsAnalysis`.

Integration role:
- Acts after liveness information exists and before final codegen, shaping load grouping for XNACK-aware execution while preserving correctness by extending pointer lifetimes.
- Updates machine liveness metadata directly by inserting synthetic kills and recomputing intervals for touched virtual regs.

Risks:
- The in-file FIXME explicitly says the pressure heuristic is fundamentally approximate: it uses global rather than exact point pressure and ignores some pressure side effects/alignment fragmentation.
- Clause formation rejects many borderline cases conservatively (frame indices, tied operands, bundled/meta interactions, physical reg overlap), which may limit profitability.
- Recomputing intervals only for touched regs assumes local repair is sufficient; bugs here would surface as liveness/RA inconsistencies.

Study notes:
- The pass is easier to understand if viewed as “clause candidate growth + post-clause KILL insertion”.
- `Defs` vs `Uses` maps are central: defs catch load-result conflicts, uses determine which pointer-like regs need lifetime extension.
- Occupancy throttling via `MFI->limitOccupancy(LastRecordedOccupancy)` is a notable cross-pass side effect.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.h`
Purpose: new-pass-manager declaration for the AMDGPU memory-clause formation pass.

Important symbols/configuration:
- `llvm::SIFormMemoryClausesPass : OptionalPassInfoMixin<...>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)` returns preserved analyses.

Dependencies:
- Only depends on `MachinePassManager.h`; implementation and legacy pass wiring are in the `.cpp`.

Integration role:
- Serves as the pipeline-facing wrapper for the XNACK clause-forming transform.

Risks:
- No explicit required/cleared properties are declared here; callers must rely on implementation/pipeline ordering to provide valid `LiveIntervals`.

Study notes:
- The header is intentionally thin; read the `.cpp` for all real semantics, especially the preserved-all behavior after internal LIS updates.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.cpp`
Purpose: AMDGPU frame lowering and prologue/epilogue construction for both entry functions and callable functions, covering scratch setup, flat scratch init, SGPR/VGPR/AGPR spill strategy, WWM handling, callee-save slot assignment, emergency scavenging slots, and final stack-pointer/frame-pointer materialization.

Important symbols/configuration:
- Hidden flag `amdgpu-spill-vgpr-to-agpr` gates VGPR-to-AGPR spill optimization.
- Utility routines:
  - Register search: `findUnusedRegister`, `findScratchNonCalleeSaveRegister`.
  - SGPR spill planning: `getVGPRSpillLaneOrTempRegister`.
  - Scratch memory ops: `buildPrologSpill`, `buildEpilogRestore`.
  - PAL GIT pointer synthesis: `buildGitPtr`.
  - EXEC save helper for WWM spills: `buildScratchExecCopy`.
- `PrologEpilogSGPRSpillBuilder`: encapsulates SGPR save/restore via memory, VGPR lane, or scratch SGPR copy.
- Entry-function setup:
  - `emitEntryFunctionPrologue`
  - `emitEntryFunctionFlatScratchInit`
  - `emitEntryFunctionScratchRsrcRegSetup`
  - `getEntryFunctionReservedScratchRsrcReg`
- Callable-function setup:
  - `emitPrologue`, `emitEpilogue`
  - `emitCSRSpillStores`, `emitCSRSpillRestores`
- Frame/RA preparation:
  - `processFunctionBeforeFrameFinalized`
  - `processFunctionBeforeFrameIndicesReplaced`
  - `determinePrologEpilogSGPRSaves`
  - `determineCalleeSaves`, `determineCalleeSavesSGPR`
  - `assignCalleeSavedSpillSlots` and block-op specialization via `assignSlotsUsingVGPRBlocks`
  - `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`
  - `allocateScavengingFrameIndexesNearIncomingSP`, `eliminateCallFramePseudoInstr`
  - stack-pointer/frame-pointer predicates `hasFPImpl`, `requiresStackPointerReference`, `mayReserveScratchForCWSR`

Dependencies:
- Deep coupling to `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `MachineFrameInfo`, `LiveRegUnits`, `RegScavenger`, stack object APIs, and AMDGPU-specific pseudos/opcodes/hardware registers (`FLAT_SCR`, `M0`, SRDs, block spill ops, WWM returns).
- Uses target calling convention data, preloaded SGPR bookkeeping, denser register-class APIs, and stack ID semantics (`Default`, `NoAlloc`, `SGPRSpill`).

Integration role:
- Central backend phase translating abstract frame/callee-save decisions into AMDGPU-specific machine instructions and reserved-register policies.
- Also cleans up earlier spill planning by converting dead SGPR/VGPR spill objects, opportunistically relocating reserved AGPR/VGPR/SGPR helpers after RA, and wiring live-ins needed by special spill paths.
- Connects function ABI setup (scratch descriptor, flat scratch, MODE replay bit) with low-level RA/spill infrastructure.

Risks:
- Control flow is highly architecture- and ABI-dependent: PAL vs HSA/Mesa, flat scratch enabled/architected, GFX9/GFX10+, GFX90A vs gfx908, wave32 vs wave64, chain/whole-wave/entry/callable functions.
- Many paths rely on finding unused physical registers; failure is fatal in several helpers.
- Stack/spill correctness depends on delayed planning across multiple phases (`determine*`, `processFunctionBeforeFrameFinalized`, `emitPrologue/Epilogue`); subtle ordering bugs could break live-ins, reserved regs, or frame index elimination.
- The code contains explicit FIXME/TODO areas around scratch setup timing, frame-pointer prediction, block allocation heuristics, spill-to-AGPR interactions, and offset-range handling.

Study notes:
- Split reading into three themes: entry-function scratch initialization, callable-function prologue/epilogue emission, and pre-finalization spill/register planning.
- `SIMachineFunctionInfo` is the main state carrier; many emitted behaviors are driven by flags and precomputed spill records stored there.
- WWM handling is a separate complexity layer: EXEC manipulation, inactive-lane saves, and special return pseudos.
- `assignSlotsUsingVGPRBlocks` and `spill/restoreCalleeSavedRegisters` show how backend-specific block spill ops compress CSR traffic.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.h`
Purpose: declaration of the AMDGPU-specific frame-lowering implementation class.

Important symbols/configuration:
- `class SIFrameLowering final : public AMDGPUFrameLowering`.
- Declares entry prologue helpers, standard `emitPrologue`/`emitEpilogue`, callee-save determination and slot assignment, CSR spill/restore hooks, frame-finalization hooks, call-frame pseudo elimination, stack-ID support, and SP/FP policy helpers.
- `hasFPImpl` is overridden in `protected`; scratch-init and scratch-resource helpers are private.

Dependencies:
- Inherits from `AMDGPUFrameLowering`; includes `SIRegisterInfo.h` because many APIs traffic in AMDGPU register classes and policies.

Integration role:
- Defines the public contract used by generic LLVM frame-lowering infrastructure and AMDGPU backend passes to ask for stack-pointer, callee-save, and prologue/epilogue behavior.

Risks:
- Header exposes a large surface area, indicating this class coordinates many backend phases; changes here have broad knock-on effects across PEI, scavenging, and target-specific lowering.

Study notes:
- The header is a roadmap: group methods into entry scratch setup, CSR handling, slot assignment/spilling, frame-finalization hooks, and SP/FP policy. The detailed behavior is all in the `.cpp`.
