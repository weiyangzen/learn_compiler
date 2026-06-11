## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`

This chunk implements major late-codegen AArch64 instruction utilities: machine combiner pattern discovery/generation, conditional branch peepholes, machine outliner policy/frame construction, copy/immediate/value description helpers, stack probing, software-pipelining loop analysis, and target-specific machine-instruction verification.

Important symbols and behavior:
- `getFMAPatterns`, `getFMULPatterns`, `getFNEGPatterns` detect FP combine opportunities such as `FMUL+FADD/FSUB -> FMADD/FMSUB/FMLA/FMLS`, indexed vector multiply forms, and `FNEG(FMADD) -> FNMADD`.
- `isThroughputPattern` whitelists many scalar/vector FMA, MLA/MLS, indexed multiply, and gather-lane patterns as throughput-improving in loops.
- `getGatherLanePattern` and `generateGatherLanePattern` optimize serial NEON lane-load chains into split parallel loads plus `ZIP1v2i64`, guarded by min-size, lane completeness, one-use checks, addressing shape, and load-fold-barrier alias safety.
- `getMachineCombinerPatterns`, `getCombinerObjective`, and `genAlternativeCodeSequence` integrate AArch64-specific patterns with LLVM’s `MachineCombiner`.
- Helper generators include `genFusedMultiply`, `genIndexedMultiply`, `genFNegatedMAD`, `genMaddR`, `genSubAdd2SubSub`, and negation variants for accumulator/indexed forms.
- `optimizeCondBranch` folds `AND reg, pow2; CBZ/CBNZ` into `TBZ/TBNZ`, and folds `CSINC wzr/xzr, wzr/xzr; TBZ/TBNZ` into `Bcc` when NZCV is not clobbered.
- Serialization helpers expose AArch64 machine operand and memory operand target flags, including page/pageoff, GOT/TLS/prel/tagged, ARM64EC call-mangle, suppress-pair, and strided-access flags.
- Machine outliner support defines `MachineOutlinerClass`, MBB flags, candidate legality, call/frame cost modeling, LR-save strategies, return-address signing constraints, BTI/PAuth handling, CFI restrictions, stack fixups, outlined call insertion, and outlined frame construction.
- `buildClearRegister`, `isCopyInstrImpl`, `isCopyLikeInstrImpl`, `isAddImmediate`, and `describeLoadedValue` provide target-specific register clearing, copy recognition, add-immediate recognition, and debug/value tracking.
- `probedStackAlloc` emits a stack-probing loop using `SUB SP`, compare, volatile load from `[SP]`, and final `MOV SP, TargetReg`.
- `AArch64PipelinerLoopInfo`, `cloneInstr`, `getIndVarInfo`, and `analyzeLoopForPipelining` recognize simple single-block counted loops suitable for modulo scheduling/pipelining.
- `verifyInstruction` checks load/store immediate ranges and validates special operand encodings such as implicit zero immediates and `MSL #8/#16`.

Dependencies visible in the chunk:
- LLVM CodeGen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineMemOperand`, `LiveRegUnits`, `MachineOutliner`, `MachineModuleInfo`.
- AArch64 backend-generated symbols: `AArch64::*` opcodes/register classes/subregisters, `AArch64MachineCombinerPattern`, `AArch64_AM`, `AArch64II`, `AArch64FunctionInfo`, `AArch64Subtarget`, `AArch64FrameLowering`, `AArch64PAuth`.
- LLVM utilities: `SmallVector`, `DenseMap`, `SmallSet`, `SmallPtrSet`, `ArrayRef`, `std::optional`, `llvm::seq`, `enumerate`, `reverse`, `all_of`, `any_of`, `erase_if`.

Integration role:
- This is target-specific glue between generic LLVM machine optimizers and AArch64 instruction semantics. It decides which instruction sequences are legal/profitable to rewrite, constructs replacement machine instructions with correct register classes, kill flags, mem operands, MI flags, and deletion lists, and protects ABI-sensitive features such as LR, SP, CFI, BTI, and pointer authentication.

Risks and sharp edges:
- Combiner correctness depends on precise one-use, unique-def, flag, and register-class constraints; missed constraints can miscompile by changing FP contraction/NSZ semantics, kill liveness, or accumulator ordering.
- Gather-lane optimization is alias-sensitive; it only checks `isLoadFoldBarrier` while walking backward and depends on the search limit and complete lane-chain recognition.
- Outliner logic is ABI-heavy: LR availability, SP fixups, PAuth signing mode, BTI, CFI count, red zone, Windows CFI, section placement, and jump-table constraints all affect legality.
- `buildOutlinedFrame` contains an assert guarding repeated stack fixups, with comments noting prior unsafe cases.
- Branch folding must preserve NZCV semantics and register use counts; the CSINC fold explicitly checks condition flags are not written between producer and branch.
- `verifyInstruction` only validates specific operand classes and load/store immediates visible through `getMemOpInfo`; broader semantic legality is handled elsewhere.

Study notes:
- Read this chunk as several target hooks collected in one file rather than one linear subsystem.
- For machine combiner work, trace flow: `getMachineCombinerPatterns` -> pattern-specific matcher -> `genAlternativeCodeSequence`.
- For outliner work, trace: `getOutlinableRanges` -> `getOutliningTypeImpl` -> `getOutliningCandidateInfo` -> `insertOutlinedCall` / `buildOutlinedFrame`.
- For ABI-sensitive changes, focus on LR/SP/NZCV/PAuth/BTI handling before opcode selection details.
- For new AArch64 opcodes, likely touch points are pattern detection, replacement generation, throughput/objective classification, copy/value-description helpers, and `verifyInstruction` operand validation.
