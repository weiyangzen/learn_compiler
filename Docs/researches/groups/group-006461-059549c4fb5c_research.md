## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegisterDefaults.h`
- Purpose: defines `SIModeRegisterDefaults`, a small value object for default `MODE` register state on AMDGPU, plus AMDGPU-specific floating-rounding encodings used by `llvm.get.rounding`.
- Important symbols: `IEEE`, `DX10Clamp`, `FP32Denormals`, `FP64FP16Denormals`; `getDefaultForCallingConv()` flips `IEEE` off for shader calling conventions; `fpDenormModeSPValue()` / `fpDenormModeDPValue()` translate `DenormalMode` into `FP_DENORM_*` hardware fields.
- Dependencies: `Utils/AMDGPUBaseInfo.h` for `CallingConv`, shader checks, and denorm encodings; `llvm/ADT/FloatingPointMode.h` for `DenormalMode` and `RoundingMode`; forward-declared `GCNSubtarget`.
- Integration role: shared policy layer between IR/function attributes, calling convention defaults, and final mode-register encoding. `isInlineCompatible()` exposes the subset of mode state considered safe for inlining decisions.
- Risks/study notes: denormal helpers encode only preserve-sign vs flush combinations visible here; full construction from `Function`/`GCNSubtarget` is external. `AMDGPUFltRounds` mixes standard `RoundingMode` values with AMDGPU-only extended cases starting at `8`, so consumers must not assume ISO `FLT_ROUNDS` numbering only.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMasking.cpp`
- Purpose: post-RA machine pass that folds common EXEC save/restore/control-flow masking sequences into more direct AMDGPU instructions, mainly `*_SAVEEXEC`, `VCMPX`, and simplified XOR/OR forms.
- Important symbols: helper recognizers `isCopyFromExec`, `isCopyToExec`, `isLogicalOpOnExec`, `getSaveExecOp`; structural cleanup via `removeTerminatorBit()` / `fixTerminators()`; dataflow checks via `findInstrBackwards()`, `isRegisterInUseBetween()`, `isRegisterInUseAfter()`.
- Main transforms:
  - `copy exec` + logical op + `copy -> exec` into `S_*_SAVEEXEC_*`.
  - `v_cmp` + `s_and_saveexec` into `s_mov` + `v_cmpx` on GFX10.3+ when liveness and kill-flag constraints hold.
  - `s_or_saveexec` + `s_xor exec, exec, saved` into `s_andn2_saveexec`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, `LiveRegUnits`, and `AMDGPU::LaneMaskConstants` to abstract wave32/wave64 EXEC/VCC opcode/register details.
- Integration role: late peephole cleanup after control-flow lowering and register allocation. It preserves CFG analyses and has both legacy and new-PM entry points.
- Risks/study notes: correctness depends on tight local pattern windows and conservative liveness checks. Kill-flag repair is explicit because moving/removing compare/saveexec instructions can invalidate verifier assumptions. Terminator-bit stripping exists because some pseudo-terminators were introduced earlier only to steer spill placement.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMasking.h`
- Purpose: declares `SIOptimizeExecMaskingPass` for the machine pass manager.
- Important symbols: single `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: only `llvm/CodeGen/MachinePassManager.h`.
- Integration role: new-PM façade for the implementation in the `.cpp`; actual optimization logic is not exposed here.
- Risks/study notes: no declared required properties or preserved analyses here; callers rely on `.cpp` behavior.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMaskingPreRA.cpp`
- Purpose: pre-register-allocation exec-mask peephole pass aimed at reducing register pressure and cleaning conservative control-flow lowering patterns before RA.
- Important symbols: `optimizeVcndVcmpPair()` folds `V_CNDMASK` + `V_CMP_NE` + `S_AND exec` into `S_ANDN2`; `optimizeElseBranch()` removes redundant `S_AND exec, savedexec` before `S_XOR_term`; `isDefBetween()` uses `LiveIntervals` to protect against moving values across live defs.
- Additional behavior: removes dead instructions backwards from `S_ENDPGM` when they have no side effects; folds single-use `COPY exec` into direct use of `exec`.
- Dependencies: `LiveIntervals`, `MachineRegisterInfo`, `GCNSubtarget`, `LaneMaskConstants`, and AMDGPU opcode metadata. This pass requires `LiveIntervalsWrapperPass` in legacy PM and fetches `LiveIntervalsAnalysis` in new PM.
- Integration role: early machine optimization before RA so later allocation sees shorter live ranges and fewer temporary exec copies.
- Risks/study notes: this pass mutates instructions while manually updating `LiveIntervals`; most complexity is in keeping interval maps consistent. It assumes SSA-like reasoning in several places and avoids transformations around PHI-sensitive ranges.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeExecMaskingPreRA.h`
- Purpose: declares `SIOptimizeExecMaskingPreRAPass`.
- Important symbols: `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: `MachinePassManager`.
- Integration role: new-PM wrapper for the pre-RA pass.
- Risks/study notes: header typo in filename comment (`.h.h`) is cosmetic only in visible code.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeVGPRLiveRange.cpp`
- Purpose: rewrites SSA/live-variable structure so VGPR/AGPR values used only on mutually exclusive divergent paths or waterfall iterations do not appear live across the whole region.
- Important symbols:
  - If/else path handling: `getElseTarget`, `collectElseRegionBlocks`, `collectCandidateRegisters`, `optimizeLiveRange`, `updateLiveRangeInThenRegion`, `updateLiveRangeInElseRegion`.
  - Waterfall handling: `collectWaterfallCandidateRegisters`, `optimizeWaterfallLiveRange`.
- Core technique: insert PHIs carrying original value on one path and `undef` on the mutually exclusive path, then retarget uses so `LiveVariables` can kill the original register earlier.
- Dependencies: `LiveVariables`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineRegisterInfo`, `SIInstrInfo`/`SIRegisterInfo`, AMDGPU structurization opcodes like `SI_IF`, `SI_ELSE`, `SI_WATERFALL_LOOP`.
- Integration role: machine-SSA optimization that preserves CFG but intentionally clears `NoPHIs` property; helps register allocation by teaching it about EXEC-based mutual exclusion that ordinary liveness cannot infer.
- Risks/study notes: correctness relies on same-loop-level defs, no live-out after endif/loop, and careful PHI handling. The pass directly edits `LiveVariables` state, so any missed alive-block or kill transfer would miscompile later RA.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeVGPRLiveRange.h`
- Purpose: declares `SIOptimizeVGPRLiveRangePass`.
- Important symbols: `run(...)`, `getRequiredProperties()` requiring `IsSSA`, and `getClearedProperties()` clearing `NoPHIs`.
- Dependencies: `MachinePassManager`.
- Integration role: communicates that the pass operates on machine SSA and may introduce PHIs.
- Risks/study notes: property declarations are important for pipeline placement; consumers must not run it after PHI elimination.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPeepholeSDWA.cpp`
- Purpose: machine peephole pass that converts ordinary vector instruction patterns into SDWA (sub-dword addressing) forms, and composes existing SDWA selections across producer/consumer chains.
- Important symbols:
  - Matching framework: abstract `SDWAOperand`, concrete `SDWASrcOperand`, `SDWADstOperand`, `SDWADstPreserveOperand`.
  - Pattern discovery: `matchSDWAOperand()` recognizes shifts, bitfield extracts, masking, and `v_or_b32` preserve patterns.
  - Conversion pipeline: `createSDWAVersion()`, `convertToSDWA()`, `legalizeScalarOperands()`.
  - Precanonicalization helpers: `pseudoOpConvertToVOP2()` and `convertVcndmaskToVOP2()`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, AMDGPU SDWA enums/opcode mappers, and `Statistic` counters.
- Integration role: late machine optimization exploiting SDWA hardware forms to avoid explicit shift/mask/or instructions and reduce instruction count. Iterates per block until no more conversions appear.
- Risks/study notes: selection-composition logic is subtle, especially with existing SDWA operands, tied preserve operands, MAC/FMAs, and modifier encoding limits (`NEG` vs `SEXT`). The pass aggressively clears kill flags after rewrites to avoid stale liveness metadata. Scalar/immediate legalization is necessary because converted SDWA instructions have tighter operand constraints.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPeepholeSDWA.h`
- Purpose: declares `SIPeepholeSDWAPass`.
- Important symbols: `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: `MachinePassManager`.
- Integration role: new-PM entry point only; implementation details stay private in `.cpp`.
- Risks/study notes: no explicit required analyses are declared here because the pass is mostly local-pattern based.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPostRABundler.cpp`
- Purpose: post-RA pass that bundles adjacent memory instructions into clauses so later scheduling/legalization does not separate them.
- Important symbols: `isBundleCandidate()`, `canBundle()`, `isDependentLoad()`, `collectUsedRegUnits()`, and `MemFlags` selecting AMDGPU memory classes (`MTBUF`, `MUBUF`, `SMRD`, `DS`, `FLAT`, `MIMG`, `VIMAGE`, `VSAMPLE`).
- Behavior: scans each MBB, skips blocks containing `SCHED_GROUP_BARRIER`/`IGLP_OPT`, groups same-kind adjacent loads or stores when later loads are not dependent on earlier defs, and removes certain synthetic post-clause `KILL` instructions if their reg-units are fully covered by bundle uses.
- Dependencies: `GCNSubtarget` for register info, `finalizeBundle`, register-unit APIs, and AMDGPU target-specific TSFlags.
- Integration role: very late scheduling/protection pass after register allocation; preserves all analyses in both PMs.
- Risks/study notes: bundling criterion is intentionally conservative and only tracks first explicit defs for dependency suppression. Meta instructions may appear inside a bundle region; comments note reliance on a later memory legalizer to unbundle as needed.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPostRABundler.h`
- Purpose: declares `SIPostRABundlerPass`.
- Important symbols: `run(...)`.
- Dependencies: `MachinePassManager`.
- Integration role: new-PM façade for the post-RA bundler.
- Risks/study notes: none visible beyond standard pass declaration.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreAllocateWWMRegs.cpp`
- Purpose: pre-allocates physical VGPRs for defs inside strict WWM/WQM regions, and optionally for SGPR spill-to-VGPR pseudos, to avoid later allocation conflicts for whole-wave semantics.
- Important symbols: `processDef()` chooses a free non-interfering physreg via `RegisterClassInfo` order and `LiveRegMatrix`; `rewriteRegs()` rewrites all operands from virtual to chosen physical registers and reserves them in `SIMachineFunctionInfo`.
- Dependencies: `LiveIntervals`, `LiveRegMatrix`, `VirtRegMap`, `RegisterClassInfo`, `SIMachineFunctionInfo`, CFG traversal via reverse post-order, AMDGPU opcodes `ENTER_STRICT_WWM/WQM`, `EXIT_STRICT_WWM/WQM`, `SI_SPILL_S32_TO_VGPR`.
- Integration role: runs before normal allocation finishes, assigning dedicated VGPRs for sensitive regions and then freezing reserved regs so later allocation avoids them.
- Risks/study notes: `processDef()` assumes a free physreg must exist and calls `llvm_unreachable` otherwise. Rewriting clears subregs by mapping onto physical subregs directly and marks operands non-renamable. The optional flag `amdgpu-prealloc-sgpr-spill-vgprs` widens scope beyond strict-WWM defs.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreAllocateWWMRegs.h`
- Purpose: declares `SIPreAllocateWWMRegsPass`.
- Important symbols: `run(...)`.
- Dependencies: `MachinePassManager`.
- Integration role: new-PM declaration for the WWM pre-allocation pass.
- Risks/study notes: no pass properties are stated here; correctness relies on analysis availability in the implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreEmitPeephole.cpp`
- Purpose: pre-emit cleanup/peephole pass for branches, GPR-index mode setup, and GFX940 MFMA-adjacent packed-op unpacking.
- Important symbols:
  - Branch simplification: `optimizeVccBranch()`, `removeExeczBranch()`, `mustRetainExeczBranch()`, `BranchWeightCostModel`.
  - Loop bookkeeping: `updateMLIBeforeRemovingEdge()` patches `MachineLoopInfo` when deleting backedges.
  - Index-mode cleanup: `optimizeSetGPR()` removes redundant `S_SET_GPR_IDX_ON/OFF` sequences.
  - MFMA overlap tuning: `collectUnpackingCandidates()`, `canUnpackingClobberRegister()`, `performF32Unpacking()`, `createUnpackedMI()`, `addOperandAndMods()`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineLoopInfo`, schedule model APIs, branch probabilities, and AMDGPU packed/MFMA opcode metadata.
- Integration role: final target-specific polish before emission, including profitability-driven removal of `s_cbranch_execz` and transforming `V_PK_*_F32` into two scalar-lane `V_*_F32_e64` ops when co-issue with MFMA is expected to help.
- Risks/study notes: branch removal is guarded by both legality and a simple latency model; loop-info repair is only implemented for specific backedge removal. Unpacking is intentionally conservative about register clobbering, side effects with empty EXEC, and instruction windows bounded by MFMA release cycles.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.cpp`
- Purpose: computes and caches machine-function program-resource metadata and encodes it into MC expressions for AMDGPU PGM_RSRC registers.
- Important symbols: `reset()` zero-initializes both scalar fields and many `MCExpr*` members using `MCConstantExpr(0)`; `getComputePGMRSrc1Reg()`, `getPGMRSrc1Reg()`, `getComputePGMRSrc2Reg()` assemble raw bitfields; `MaskShift()` combines symbolic fields; `getFunctionCodeSize()` caches code size by summing non-meta instruction sizes with block alignment.
- Dependencies: `GCNSubtarget`, `SIDefines.h` bitfield macros like `S_00B848_*`, `AMDGPUBaseInfo` feature helpers, `MCExpr`/`MCBinaryExpr`/`MCConstantExpr`.
- Integration role: bridges backend resource accounting with final assembler/emitter encoding, keeping symbolic `MCExpr` support instead of forcing everything to constants.
- Risks/study notes: register-field packing differs between compute and graphics calling conventions and by subtarget features such as DX10 clamp/IEEE mode, RR_WG mode, and max user-SGPR count. `getFunctionCodeSize()` explicitly notes it does not account for multiple functions.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.h`
- Purpose: defines `SIProgramInfo`, the shared data structure for kernel/entry-function resource usage and PM4 register fields.
- Important symbols: cached `CodeSizeInBytes`; PGM_RSRC1/2-related fields (`VGPRBlocks`, `SGPRBlocks`, `FloatMode`, `UserSGPR`, `LdsSize`, etc.); extra accounting fields like `NumVGPR`, `NumSGPR`, spills, occupancy, dynamic-call-stack, and `VCCUsed`.
- Dependencies: `CallingConv`, forward declarations for `GCNSubtarget`, `MCContext`, `MCExpr`, `MachineFunction`, plus `optional`.
- Integration role: central container passed among later AMDGPU backend stages that need both numeric policy flags and symbolic expressions for final emission.
- Risks/study notes: many members are `const MCExpr *`, so `reset()` must be called with a valid `MachineFunction` context before use if zero-expression pointers are required. Comments note that constructor defaults alone are not enough for the symbolic members.
