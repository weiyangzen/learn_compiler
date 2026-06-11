## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfbf.td`
- Purpose: TableGen definitions for experimental `Zvfbfmin`/`Zvfbfwma` BF16 vector support, covering real instructions, pseudo families, and intrinsic/SelectionDAG pattern bindings.
- Important symbols: real ops `VFWCVTBF16_F_F_V`, `VFNCVTBF16_F_F_W`, `VFWMACCBF16_V`; BF16 widening map `AllWidenableIntToBF16Vectors`; large pseudo families such as `VPseudoVALU_*_BF16`, `VPseudoVFWALU_*_BF16`, `VPseudoVNCVTD_*_BF16`, and the `_ALT` pseudo namespace under `HasVInstructionsBF16`.
- Dependencies/config: heavily relies on shared RVV multiclasses (`VPseudoBinary*`, `VPatConversion*`, `Sched*`) plus predicates like `HasStdExtZvfbfmin`, `HasStdExtZvfbfwma`, `HasStdExtZvfofp8min`, and alternative-format gating via `AltFmtType = IS_ALTFMT`; many ops declare `Uses = [FRM, VL, VTYPE]` and `mayRaiseFPException = true`.
- Integration role: this file is the BF16 wiring layer between ISA encodings, pseudo instruction space, scheduling classes, and intrinsic lowering for arithmetic, compare, conversion, scalar move, merge, and slide operations.
- Risks/study notes: duplicated pseudo names for widening add/sub (`PseudoVFWADD_ALT`, `PseudoVFWSUB_ALT`) intentionally cover both `VV/VF` and `WV/WF` forms; conversion pattern names are very similar, so study with attention to `V` vs `W` direction and whether rounding-mode variants use `VPatConversion` or `VPatConversionRoundingMode`.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfofp8min.td`
- Purpose: experimental `Zvfofp8min` TableGen support for OFP8 conversion instructions, especially BF16<->OFP8 and FP32->OFP8 narrowing.
- Important symbols: real instructions `VFNCVTBF16_SAT_F_F_W`, `VFNCVT_F_F_Q`, `VFNCVT_SAT_F_F_Q`; LMUL helper `MxListQ`; widening map `AllWidenableInt8ToFloat32Vectors`; `QVRClass` for quartering/widening register-class selection.
- Dependencies/config: gated by `HasStdExtZvfofp8min`; uses `AltFmtType` to split regular vs alternate-format pseudo namespaces; pseudo builders here are explicitly `NoSched`, so scheduling is deferred to reuse sites/pattern users rather than attached locally.
- Integration role: extends existing BF16 conversion names (`PseudoVFWCVTBF16_F_F`, `PseudoVFNCVTBF16_*`) so the OFP8 extension can reuse intrinsic names while switching predicates/alt-format routing.
- Risks/study notes: naming is easy to confuse because `PseudoVFWCVTBF16_F_F` appears here too, but under a different predicate and with OFP8 semantics; `Q` forms use a custom LMUL remap rather than standard `MxListW`, so verify lane-size assumptions when following FP32 narrowing paths.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvk.td`
- Purpose: main TableGen file for vector crypto (`Zvk`) instructions, their pseudos, scheduling, and pattern matching from DAG nodes and RISC-V intrinsics.
- Important symbols: custom operand `tuimm5`; instruction classes `VCLMUL_MV_V_X`, `RVInstIVI_VROR`, `ZvkALUV*`, `VAES_MV_V_S`; real op groups for `Zvbb`, `Zvbc`, `Zvkb`, `Zvkg`, `Zvkn*`, `Zvks*`; extensive pseudo families such as `VPseudoVAESMV`, `VPseudoVSHA2MS`, `VPseudoVCLMUL_VV_VX`, `VPseudoVROT_VV_VX_VI`.
- Dependencies/config: uses many extension predicates (`HasStdExtZvbb`, `HasStdExtZvbcOrZvbc32e`, `HasStdExtZvkb`, `HasStdExtZvkg`, `HasStdExtZvkned`, etc.), shared RVV pseudo scaffolding, and custom immediate transforms `InvRot{8,16,32,64}Imm`.
- Integration role: this is the full lowering surface for vector crypto, connecting ISA encodings, no-mask crypto pseudos, SelectionDAG patterns (`clmul`, rotates, bit ops), VL-aware patterns, and policy-aware intrinsic patterns.
- Risks/study notes: there are three parallel lowering layers here: direct SDNode patterns, VL patterns, and intrinsic/codegen patterns; rotate-left immediate lowering is intentionally implemented via `vror.vi` with inverted immediates, and several no-mask crypto pseudos tie `vd` as both input and output, so tail-policy/passthru semantics matter.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvvm.td`
- Purpose: defines experimental integrated matrix extension instructions in the `Zvvm` family.
- Important symbols: custom `VScaleAsmOperand`/`VScaleOp` for mandatory `v0.scale`; instruction classes `VIMEMACVV`, `VFMEMACVV`, `VFMEMACScaleVV`, `VIFMEMACScaleVV`; real ops for integer matrix MAC (`VMMACC_VV` etc.) and floating/scaled variants (`VFWMMACC_VV_SCALE`, `VFWIMMACC_VV`, etc.).
- Dependencies/config: gated by `HasStdExtZvvmm` and `HasStdExtZvvfmm`; FP forms mark `Uses = [FRM, VL, VTYPE]` and `mayRaiseFPException = true`; scale forms require `vm = 0` and explicit `VScaleOp`.
- Integration role: MC/asm encoding layer for the matrix ISA subset, including special microscaling syntax and temporary MC bring-up enablement for integer-input MX forms.
- Risks/study notes: there are no pseudos or patterns here, only instruction definitions; the comment explicitly says integer-input microscaling forms are temporarily over-gated under experimental `zvvfmm`, so feature modeling is incomplete by design.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvzip.td`
- Purpose: TableGen support for `Zvzip` structured-data reordering instructions and their pseudo/pattern layers.
- Important symbols: real ops `VZIP_VV`, `VUNZIPE_V`, `VUNZIPO_V`, `VPAIRE_VV`, `VPAIRO_VV`; type map `AllZvzipVectors`; pseudo families `VPseudoVZIP`, `VPseudoVUNZIP`; custom VL SDNodes `vpaire_vl`, `vpairo_vl`, `vzip_vl`.
- Dependencies/config: gated by `HasStdExtZvzip`; uses widening/earlyclobber constraints (`WidenV`, `VS2Constraint`, `Vrgather`) and shared RVV pattern helpers such as `VPatBinaryW_VV`, `VPatUnaryNoMask`, `VPatBinaryVL_V`.
- Integration role: bridges scalar TableGen instruction defs to intrinsic lowering and VL-aware DAG nodes for zip/unzip/pair operations across integer and FP/BF16 vector types.
- Risks/study notes: unzip works from wider input to narrower output, so the `VTypeInfoToWide` table is used “in reverse” compared with many widening ops; masked unzip support exists, but `vzip`/`vpair*` use custom VL nodes instead of simple intrinsic-only coverage.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrPredicates.td`
- Purpose: central catalog of target instruction predicates and scheduling predicates used across codegen, sched models, and MIR/MC matching.
- Important symbols: sched predicates like `VLDSX0Pred`, `SingleElementVecFP64SchedPred`, `RV32SchedPred`; TIIPredicates such as `isSEXT_W`, `isZEXT_W`, `isSelectPseudo`, `isVectorConfigInstr`, `isScalarExtractInstr`, `isFaultOnlyFirstLoad`, `ignoresVXRM`.
- Dependencies/config: built from generic predicate combinators (`CheckOpcode`, `CheckRegOperand`, `CheckImmOperand`, `!instances<Pseudo>(regex)`); several predicates depend on regex expansion of pseudo opcode sets.
- Integration role: these predicates let later passes and machine models recognize semantic instruction classes without hardcoding full opcode lists repeatedly.
- Risks/study notes: some predicates operate on MCInst operand numbering rather than MachineInstr numbering, noted explicitly for `VLDSX0Pred`; regex-based pseudo collection is powerful but can silently change behavior when new pseudo names match the pattern.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInterleavedAccess.cpp`
- Purpose: target lowering support for interleaved/deinterleaved vector memory accesses, converting IR patterns into RISC-V segmented load/store intrinsics.
- Important symbols: legality check `isLegalInterleavedAccessType`; intrinsic ID tables for fixed/scalable `vlseg/vlsseg/vsseg/vssseg`; helper `getMemOperands`; lowering entry points `lowerInterleavedLoad`, `lowerInterleavedStore`, `lowerDeinterleaveIntrinsicToLoad`, `lowerInterleaveIntrinsicToStore`.
- Dependencies/config: depends on RVV legality (`isTypeLegal`, `isLegalElementTypeForRVV`, LMUL decoding), VP/masked intrinsics, tuple intrinsics for scalable vectors, and strict factor limit handling through fixed intrinsic arrays indexed by `Factor - 2`.
- Integration role: this is the IR-to-intrinsic transform used by the generic interleaved access pass to map legal RISC-V vector cases onto segmented memory instructions.
- Risks/study notes: support is limited to factors `<= 8`, “gap mask” cases where skipped fields are trailing, and EVL multiples of factor for VP ops; fixed and scalable paths diverge substantially, with scalable paths materializing `riscv.vector.tuple` values and explicit policy/SEW operands.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVLandingPadSetup.cpp`
- Purpose: machine pass that inserts landing-pad label setup before indirect control-flow instructions when branch protection requires it.
- Important symbols: `RISCVLandingPadSetup` pass, use of external `PreferredLandingPadLabel`, and insertion of `LUI X7, Label` before `PseudoBRIND`, `PseudoCALLIndirect`, `PseudoTAILIndirect`.
- Dependencies/config: requires `RISCVMachineFunctionInfo::hasCFProtectionBranch()` and validates the CLI-provided label as unsigned 20-bit; pass preserves CFG.
- Integration role: late machine-function fixup for control-flow integrity / landing-pad conventions, adding an implicit-kill use of `X7` to the protected indirect branch/call/tail pseudo.
- Risks/study notes: zero label is treated as a no-op because `Zicfilp` does not check `X7` for zero; only fixed labels are supported, and the pass mutates every matching indirect op in the function.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVLateBranchOpt.cpp`
- Purpose: late machine pass that folds statically decidable conditional branches into unconditional branches or fallthroughs.
- Important symbols: `RISCVLateBranchOpt::runOnBasicBlock`, `RISCVInstrInfo::getCondFromBranchOpc`, `isFromLoadImm`, `evaluateCondBranch`, `removeBranch`, `insertBranch`.
- Dependencies/config: relies on `analyzeBranch` returning a simple conditional form with exactly three condition operands, and on both compared operands tracing back to load-immediate patterns.
- Integration role: post-RA/control-flow cleanup to eliminate dead conditionality after constant materialization has settled.
- Risks/study notes: only simple branch shapes are handled; successor lists are rebuilt manually after removing the branch, so correctness depends on `analyzeBranch`/`insertBranch` matching the CFG form exactly.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVLoadStoreOptimizer.cpp`
- Purpose: combines adjacent loads/stores into vendor/MIPS paired forms and fixes invalid RV32 `Zilsd` pseudo pairs after register allocation.
- Important symbols: top-level `RISCVLoadStoreOpt` pass; pairing path `tryToPairLdStInst`, `findMatchingInsn`, `mergePairedInsns`, `tryConvertToXqcilsmLdStPair`, `tryConvertToXqcilsmMultiLdSt`, `tryConvertToMIPSLdStPair`; repair path `fixInvalidRegPairOp`, `isValidZilsdRegPair`, `splitLdSdIntoTwo`.
- Dependencies/config: requires `NoVRegs`, `AAResultsWrapperPass`, `RISCVInstrInfo::isPairableLdStInstOpc/isLdStSafeToPair`, subtarget feature checks for `useMIPSLoadStorePairs`, `hasVendorXqcilsm`, `hasStdExtZilsd`, and uses `LiveRegUnits` plus alias analysis to prove safe motion/merging.
- Integration role: machine-level peephole/combiner for paired-memory encodings and a post-RA legalization step for RV32 paired pseudos.
- Risks/study notes: Xqcilsm multi-load/store formation only scans top-down and only for simple reg+imm forms; `splitLdSdIntoTwo` preserves symbolic offsets but clones 8-byte memrefs conservatively onto each 4-byte split op, noted by FIXME.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.cpp`
- Purpose: implementation of per-function RISC-V machine metadata, cloning/YAML plumbing, and policy derivation from function/module attributes.
- Important symbols: ctor reading `cf-protection-branch`, `stack-probe-size`, and `probe-stack`; `getInterruptStackKind`; `getPushPopKind`; `hasImplicitFPUpdates`; `addSExt32Register`/`isSExt32Register`.
- Dependencies/config: depends on `RISCVSubtarget` frame alignment, module flags, function attributes like `interrupt`, `probe-stack`, `stack-probe-size`, and extension checks (`Zcmp`, vendor `Xqccmp`).
- Integration role: central store for backend state that later passes/query code use for stack layout, interrupt lowering, push/pop strategy, CFI behavior, and control-flow protection.
- Risks/study notes: stack probe size is rounded down to transient stack alignment but clamped to at least alignment; push/pop selection is intentionally disabled for varargs and SiFive interrupt cases, and `CFProtectionBranch` is module-flag driven rather than per-function.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineFunctionInfo.h`
- Purpose: declaration of the RISC-V-specific `MachineFunctionInfo` payload and its YAML serialization shape.
- Important symbols: state fields for varargs, RVV stack sizing/alignment, libcalls, push/pop, interrupt CSR spill slots, indirect arg forwarding, sign-extended registers, dynamic allocation, and `CFProtectionBranch`; public queries like `useSaveRestoreLibCalls`, `isPushable`, `useQCIInterrupt`, `useSiFiveInterrupt`, `hasImplicitFPUpdates`.
- Dependencies/config: includes `RISCVSubtarget`, `MachineFunction`, MIR YAML mapping, and exposes enums `PushPopKind` and `InterruptStackKind`.
- Integration role: contract used across frame lowering, interrupt handling, branch protection, musttail forwarding, and MIR serialization/deserialization.
- Risks/study notes: several getters lazily allocate stack objects or depend on function/subtarget state; `useSaveRestoreLibCalls` and push/pop decisions intentionally embed ABI/feature exclusions, so callers should prefer these helpers instead of duplicating logic.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.cpp`
- Purpose: custom pre-RA machine scheduler strategy for RISC-V, extending `GenericScheduler` with `vsetvli`-aware heuristics.
- Important symbols: `RISCVPreRAMachineSchedStrategy::tryCandidate`, `getVSETVLIInfo`, `tryVSETVLIInfo`, `schedNode`, and the tracked boundary states `TopInfo`/`BottomInfo`.
- Dependencies/config: depends on `RISCVVSETVLIInfoAnalysis`, `RISCVII::hasSEWOp`, `VSETVLIInfo::isCompatible`, live intervals from scheduler context, and subtarget flag `enableVsetvliSchedHeuristic()`.
- Integration role: biases scheduling toward adjacent instructions with compatible RVV configuration requirements, aiming to reduce extra `vsetvli` traffic without rewriting the full generic scheduler.
- Risks/study notes: the file intentionally copies much of `GenericScheduler::tryCandidate`, so upstream scheduler changes can drift; the custom heuristic only runs when earlier generic reasons did not already choose a stronger candidate.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.h`
- Purpose: declaration of the custom pre-RA RISC-V scheduling strategy class.
- Important symbols: `RISCVPreRAMachineSchedStrategy`, embedded `RISCVVSETVLIInfoAnalysis`, cached `TopInfo`/`BottomInfo`, and overrides for `tryCandidate`, `enterMBB`, `leaveMBB`, `schedNode`.
- Dependencies/config: extends `GenericScheduler` and requires a `MachineSchedContext` carrying the current `MachineFunction` and `LIS`.
- Integration role: header-level interface consumed by scheduler setup code elsewhere to instantiate RISC-V-specific machine scheduling.
- Risks/study notes: the class is lightweight but stateful across MBB entry/exit; correctness of the `.cpp` heuristic depends on the cached `VSETVLIInfo` state staying synchronized with top/bottom scheduling boundaries.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMacroFusion.td`
- Purpose: TableGen definitions for macro-fusion predicates/tuning knobs covering arithmetic, loads, logic, shifts, and bit-extract patterns.
- Important symbols: fusion defs such as `TuneLUIADDIFusion`, `TuneAUIPCADDIFusion`, `TuneLDADDFusion`, `TuneFusionMulAdd`, `TuneFusionAddMem`, `TuneFusionShiftBitExtract`; shared opcode lists `Load`, `LoadStore`, `LogicOp`, `LogicImmOp`, `ShiftLeft`, `ShiftRight`.
- Dependencies/config: uses `SimpleFusion`/`Fusion` templates plus MC predicate combinators (`CheckOpcode`, `CheckSameRegOperand`, `CheckImmOperandRange`); some fusions set `IsCommutable = 1` or add `epilog` code predicates for width matching and immediate comparisons.
- Integration role: declarative tuning surface for subtarget scheduling/microarchitecture models to enable specific fusion opportunities.
- Risks/study notes: several patterns rely on subtle operand constraints not obvious from the name, especially `mul-add`, `add-mem`, and shifted extract fusion; because these are tune predicates, support is opt-in via subtarget hooks rather than unconditional legality.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMakeCompressible.cpp`
- Purpose: machine pass that rewrites register/offset usage to make more load/store instructions encodable in compressed forms when that reduces code size.
- Important symbols: helpers `log2LdstWidth`, `offsetMask`, `compressedLDSTOffsetMask`, `compressibleSPOffset`, `getBaseAdjustForCompression`, `isCompressedReg`, `isCompressibleLoad/Store`; analysis/transform pipeline `getRegImmPairPreventingCompression`, `analyzeCompressibleUses`, `updateOperands`, `runOnMachineFunction`.
- Dependencies/config: only runs for `minsize` functions and when `Zca` is enabled; feature-aware for `Zcb`, `Zcf`, `Zcd`, `Zclsd`, and vendor `Xqcilo`/`Xqcilia`; uses `RegScavenger` to find a compressed physical register available across the use range.
- Integration role: late size optimization pass that introduces base copies or adjusted bases so existing generic/compressed lowering can emit 16-bit encodings.
- Risks/study notes: profitability is hardcoded in terms of byte savings and differs for plain compressed ops vs `QC_E_*`; stores with large offsets deliberately avoid rewriting the value register path because that could change the address when source and base alias.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMergeBaseOffset.cpp`
- Purpose: SSA machine pass that folds address-calculation offsets into base-global lowering sequences and, in some cases, directly into memory ops or scaled vendor memory forms.
- Important symbols: pattern detector `detectFoldable`; offset folders `detectAndFoldOffset`, `foldOffset`, `foldLargeOffset`, `foldShiftedOffset`; memory folding helpers `foldIntoMemoryOps`, `foldShxaddIntoScaledMemory`.
- Dependencies/config: handles `LUI`/`AUIPC`/`PseudoMovAddr`/`QC_E_LI` medlow/medany forms, requires SSA, and uses `MachineRegisterInfo` one-use checks heavily; vendor-specific scaled-memory folding requires `Xqcisls` on RV32.
- Integration role: canonical late peephole that shortens global-address sequences and can retarget users from temporary address registers back to the original base-defining instruction.
- Risks/study notes: AUIPC folding is bounded by global object size to avoid moving outside object reach; `foldIntoMemoryOps` requires every use to be a compatible memory use with the same offset, including special handling for inline asm memory constraints and SFB pseudo loads.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMoveMerger.cpp`
- Purpose: post-RA peephole pass merging eligible move pairs into `Zcmp`/`Xqccmp` combined moves or into paired GPR-copy idioms for RV32 `Zdinx`/`P`.
- Important symbols: candidate tests `isCandidateToMergeMVA01S`, `isCandidateToMergeMVSA01`, `isGPRPairCopyCandidateEven/Odd`; search/merge routines `findMatchingInst`, `findMatchingInstPair`, `mergePairedInsns`, `mergeGPRPairInsns`, `mergeMoveSARegPair`.
- Dependencies/config: requires subtarget support for `Zcmp`, vendor `Xqccmp`, or RV32 paired-copy support (`Zdinx` or `P`); uses `RISCVInstrInfo::isCopyInstrImpl`, `LiveRegUnits`, and register-pair/subreg queries from `TargetRegisterInfo`.
- Integration role: compressibility/idiom formation pass that replaces adjacent compatible copies with specialized compact instructions after register allocation has fixed physical registers.
- Risks/study notes: the pass is conservative about intervening defs/uses and may stop early once a conflicting copy is seen; paired-copy opcode selection differs by extension (`FSGNJ_D_IN32X` for `Zdinx`, `PADD_DW` for `P`), so semantics come from target-specific “copy via pair” instructions rather than generic moves.
