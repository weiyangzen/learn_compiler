## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISchedule.td`
- Purpose: TableGen scheduling model for AMDGPU/SI-family targets. It defines `SchedWrite`/`SchedRead` kinds, machine models, hardware resources, latencies, read advances, and per-generation `InstRW` mappings used by LLVM’s scheduler and `llvm-mca`.
- Important symbols/configuration: `SISchedMachineModel` sets `CompleteModel=1`, `MicroOpBufferSize=1`, `IssueWidth=1`, `PostRAScheduler=1`, and `MispredictPenalty=20`. Resource model is built from `HWBranch`, `HWExport`, `HWLGKM`, `HWSALU`, `HWVMEM`, `HWVALU`, `HWTransVALU`, `HWRC`, `HWXDL`. `SICommonWriteRes` centralizes common write latencies and `ReadAdvance` rules.
- Dependencies: Uses `SIInstrInfo` in `PredicateProlog`, scheduler predicates (`SchedPredicate`, `SchedReadVariant`, `SchedWriteVariant`), and AMDGPU operand enums like `AMDGPU::OpName::*` for MFMA/WMMA format checks.
- Integration role: Provides the scheduling side that instruction definitions consume through `SchedRW`/`InstRW`; per-model blocks (`SIFullSpeedModel`, `GFX10SpeedModel`, `GFX1250SpeedModel`, etc.) specialize latency/resource behavior for each generation and matrix instruction family.
- Risks and study notes: Several comments admit approximations (`FIXME`, guessed barrier latency, “not reflected in MCA”). Regex-based `InstRW` matching is brittle if opcode names change. Dummy writes intentionally set `NumMicroOps = 0` to avoid multi-def instructions looking multi-issue. The biggest thing to study is how the same abstract write (`WriteDouble`, `WriteFloatFMA`, `Write*MAI`, `Write*WMMA`) gets very different timing depending on `SchedModel`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.cpp`
- Purpose: `SIShrinkInstructions` is a machine pass that reduces AMDGPU instruction size and sometimes improves encodings by converting e64/VOP3 forms to e32 or special compact opcodes when legality permits.
- Important symbols/configuration: Core helpers are `foldImmediates`, `shouldShrinkTrue16`, `shrinkScalarCompare`, `shrinkMIMG`, `shrinkMadFma`, `shrinkScalarLogicOp`, `matchSwap`, and `tryReplaceDeadSDST`. `NumInstructionsShrunk` and `NumLiteralConstantsFolded` track effects. `IsPostRA` gates transforms that require final physical-register knowledge.
- Dependencies: Heavy use of `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, AMDGPU opcode/operand helpers, and instruction mutation/build APIs. The pass relies on target queries like `hasVOP3Literal`, `hasSCmpK`, `hasSwap`, `hasTrue16BitInsts`, and `hasFmaakFmamkF64Insts`.
- Integration role: Acts as a late AMDGPU peephole/code-size pass. Pre-RA it often only sets register-allocation hints (notably toward `VCC`), while post-RA it performs concrete opcode rewrites, literal folding, NSA-to-non-NSA MIMG shrinking, `v_swap` formation, and `*_AK`/`*_MK` MAD/FMA conversions.
- Risks: Many transforms are correctness-sensitive around register classes, tied operands, kill/undef flags, and implicit defs/uses. `True16` shrinking is explicitly blocked if registers are outside low-128 VGPR subsets. `matchSwap` does nontrivial local motion reasoning and preserves implicit defs manually. `shrinkMIMG` rewrites operands and reties TFE/LWE cases, so operand layout assumptions matter.
- Study notes: The pass order inside `run` matters. It first handles special move rewrites and swap fusion, then scalar compact forms, then MIMG/MAD/FMA-specific shrinking, and finally generic VOP3-to-e32 shrinking plus a last `foldImmediates` pass on the rebuilt instruction.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.h`
- Purpose: Declares the new pass-manager entrypoint `SIShrinkInstructionsPass`.
- Important symbols/configuration: `SIShrinkInstructionsPass` inherits `OptionalPassInfoMixin` and exposes `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: Only `llvm/CodeGen/MachinePassManager.h` is needed here.
- Integration role: This is the PM-facing declaration paired with the implementation in the `.cpp`; legacy pass plumbing remains in the `.cpp`.
- Risks and study notes: Header is intentionally minimal. Any behavior details, preserved analyses, and legacy factory APIs are only visible in the implementation file.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.cpp`
- Purpose: Small utility for sanitizing debug info after spill frame indices become invalid.
- Important symbols/configuration: `clearDebugInfoForSpillFIs(MachineFrameInfo &, MachineBasicBlock &, const BitVector &)` scans `isDebugValue()` instructions and replaces matching spill frame-index operands with a null `Register()`.
- Dependencies: Uses `MachineFrameInfo`, `MachineBasicBlock`, and `BitVector`.
- Integration role: Helper for spill/reload or frame-object cleanup code in AMDGPU backend passes; it only touches debug operands and ignores fixed frame objects.
- Risks: The file’s own `FIXME` says this loses precision by dropping the frame index instead of rebuilding a correct value/`DIExpression`. That means debug info remains valid enough not to reference dead FIs, but may become less informative.
- Study notes: This is deliberately narrow: no CFG changes, no non-debug mutation, and no attempt to recover alternate variable locations.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.h`
- Purpose: Declaration for the spill-debug cleanup helper.
- Important symbols/configuration: Forward declares `BitVector`, `MachineBasicBlock`, `MachineFrameInfo`, and declares `clearDebugInfoForSpillFIs`.
- Dependencies: Kept light via forward declarations.
- Integration role: Shared declaration for backend code that needs to scrub dead spill frame indices from debug-value instructions.
- Risks and study notes: No policy lives here beyond the API contract; semantics are defined entirely in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.cpp`
- Purpose: Implements AMDGPU whole-quad/whole-wave execution-state lowering. The pass analyzes where shader code needs `WQM`, `StrictWWM`, `StrictWQM`, or `Exact`, then inserts/save-restores EXEC transitions and lowers related pseudo instructions.
- Important symbols/configuration: State bits are `StateWQM`, `StateStrictWWM`, `StateStrictWQM`, `StateExact`. Analysis state is stored in `InstrInfo`, `BlockInfo`, `StateTransition`, plus worklists over `WorkItem`. Key routines are `scanInstructions`, `analyzeFunction`, `propagateInstruction`, `propagateBlock`, `processBlock`, `lowerBlock`, `lowerKillI1`, `lowerKillF32`, `lowerInitExec`, `lowerLiveMaskQueries`, `lowerCopyInstrs`, and `splitBlock`.
- Dependencies: Uses `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `AMDGPULaneMaskUtils`, `LiveIntervals`, dominator/post-dominator trees, calling convention info, and machine CFG/mutation helpers. The pass maintains liveness/maps explicitly through `LIS`.
- Integration role: This is a central AMDGPU machine pass for pixel-shader derivative correctness and exact-mode side-effect control. It recognizes pseudo ops and intrinsics such as `WQM`, `SOFT_WQM`, `STRICT_WWM`, `STRICT_WQM`, `SI_KILL_*`, `SI_DEMOTE_I1`, `SI_INIT_EXEC*`, `SI_PS_LIVE`, and `V_SET_INACTIVE_B32`, and rewrites them into concrete EXEC/livemask operations.
- Risks: The logic is stateful and easy to miscompile if propagation, SCC preservation, or block splitting is wrong. It deliberately updates and preserves `LiveIntervals`, `SlotIndexes`, and dominator structures incrementally; any missed update would destabilize later passes. Exact/WQM transitions also depend on hardware-specific lane-mask opcodes in `LMC`.
- Study notes: The analysis scans blocks in reverse post-order so defs are seen before uses. `LiveMaskReg` starts as `EXEC` but becomes a saved virtual mask if kills/WQM/live-mask queries require it. `processBlock` computes safe transition points, including SCC save/restore handling, and `lowerBlock` does second-phase lowering after transitions are known.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.h`
- Purpose: Declares the new pass-manager wrapper `SIWholeQuadModePass`.
- Important symbols/configuration: `run(MachineFunction &, MachineFunctionAnalysisManager &)` and `getClearedProperties()` clearing `MachineFunctionProperties::IsSSA`.
- Dependencies: `llvm/CodeGen/MachinePassManager.h`.
- Integration role: New-PM surface for the WQM lowering implementation; the legacy pass class and initialization live in the `.cpp`.
- Risks and study notes: The `IsSSA` clearing is important context: the pass may split blocks and lower pseudos in ways that invalidate machine SSA form.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SMInstructions.td`
- Purpose: Large TableGen source defining AMDGPU scalar-memory instructions: pseudo forms, real encodings, selection patterns, cache-policy operands, scalar atomics, probes, discards, and prefetches across GFX6 through GFX13.
- Important symbols/configuration: Core abstractions are `SM_Pseudo`, `SM_Real`, `OffsetMode` (`IMM_Offset`, `SGPR_Offset`, `SGPR_IMM_Offset`, `SGPR_IMM_OptOffset`), load/store/atomic/probe/prefetch pseudo classes, and generation-specific real encoders like `SMRD_Real_si`, `SMEM_Real_vi`, `SMEM_Real_gfx10`, `SMEM_Real_gfx11`, `SMEM_Real_gfx12`, `SMEM_Real_gfx13`. Selection support comes from `SMRDLoadPat`, `SMRDImm`/`SMRDSgpr*` complex patterns, `SMRD_Pattern`, `SMLoad_Pattern`, `ScalarLoadWithExtensionPat`, `ScalarBufferLoadIntrinsicPat`, and `SMPrefetchPat`. `SMInfoTable` builds opcode metadata.
- Dependencies: Built on AMDGPU TableGen infrastructure (`InstSI`, `SIMCInstr`, encoding families, register classes, subtarget predicates, cache-policy operands, pattern fragments, complex selectors). Scheduling is tied to `SchedRW = [WriteSMEM]`, which links back to the scheduling definitions in `SISchedule.td`.
- Integration role: This file is both ISA description and instruction-selection glue. It controls assembler/disassembler encodings, pseudo-to-real expansion, legal operand forms, mnemonic aliases (`S_LOAD_B32` etc. on newer generations), and the preference for SMRD/SMEM scalar loads over other memory paths via pattern complexity.
- Risks: There are many generation-specific encoding differences and explicit caveats: GFX8 vs GFX9 offset semantics, alternate non-parsable GFX9 SGPR encodings, M0 hazards avoided via `SReg_32_XM0*`, and differing cache-policy bit layouts on GFX10+ and GFX12+. Because pseudo flags are copied into real instructions, mismatches can silently affect side effects, atomic flags, or named operands.
- Study notes: The pseudo layer is the semantic center; real classes mostly copy flags and map bitfields. The file also shows the ISA evolution clearly: SI/CI use SMRD-style encodings, VI/GFX9 unify on SMEM, GFX10+ reshuffles cache bits, and GFX12/GFX13 add narrower op fields plus scalar prefetch/load-extension forms.
