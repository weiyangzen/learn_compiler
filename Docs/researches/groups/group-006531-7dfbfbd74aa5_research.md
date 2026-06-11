## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrInfo.td`
- Purpose: TableGen definition hub for microMIPS instruction operands, instruction classes, concrete opcodes, selection patterns, and asm aliases.
- Important symbols/configuration: custom operand/asm classes such as `mem_mm_*`, `brtarget*_mm`, `reglist/reglist16`; reusable instruction classes like `LoadMM16`, `CompactBranchMM`, `JumpLinkMM`, `StoreMultMM16`; heavy use of predicates such as `ISA_MICROMIPS`, `ISA_MICROMIPS32_NOT_MIPS32R6`, `ASE_EVA`, `ASE_VIRT`, `RelocPIC`.
- Dependencies: relies on many encoder/decoder/parser hooks implemented elsewhere (`getMemEncoding...`, `DecodeMem...`, `parseMemOperand`, `printMemOperand`), shared MIPS TableGen classes (`InstSE`, `MicroMipsInst16`, `ArithLogicR`, `SetCC_I`, `MipsPat`, `WrapperPat`, etc.), and register classes like `GPR32Opnd`, `GPRMM16Opnd`.
- Integration role: this file is the executable spec for microMIPS MC/codegen behavior: it defines encodings, asm syntax, ISel patterns, pseudo lowering hooks, and aliasing for both 16-bit and 32-bit microMIPS forms.
- Risks: correctness depends on tight coupling with C++ encoder/decoder helpers and exact immediate constraints; many forms are feature-gated, so predicate mistakes can silently expose wrong encodings; `Reduce`-style consumers depend on specific opcodes existing here; duplicated `MovzPats`/`MovnPats` blocks are visible and worth checking for intentional duplication versus maintenance drift.
- Study notes: start from operand classes and immediate leaves, then the reusable instruction templates, then concrete `def`s, then the bottom-of-file `MipsPat`/alias section to understand how IR and asm map onto microMIPS instructions.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsSizeReduction.cpp`
- Purpose: post-isel `MachineFunctionPass` that rewrites eligible microMIPS instructions into smaller encodings, or combines adjacent pairs into one instruction.
- Important symbols/configuration: `ReduceEntry`, `ReduceTable`, `OperandTransfer`, `ReduceType`, helpers like `ReduceXWtoXWSP`, `ReduceXWtoXWP`, `ReduceMoveToMovep`, `ReduceXORtoXOR16`; `NumReduced` statistic; pass name/debug type `micromips-reduce-size`.
- Dependencies: uses `MipsInstrInfo`, `MipsSubtarget`, machine IR APIs, and concrete opcode names from generated MIPS enums; transformation validity is tied directly to encodings defined in the TableGen files.
- Integration role: a late size-optimization pass for microMIPS32r2/non-r6 only; it scans each MBB, skips bundles/transients, consults `ReduceTable` via `equal_range`, and mutates or replaces instructions in place.
- Risks: table ordering is mandatory for `equal_range`; several transforms assume exact operand positions and adjacent instruction layout; pair-combining only looks at the next instruction and ignores broader scheduling/aliasing context; hardcoded register admissibility (`ConsecutiveRegisters`, MOVEP allowed sets) can become stale if ISA modeling changes.
- Study notes: the table is the real control plane; read each `ReduceEntry` with its helper. `ReplaceInstruction` is the core mutator and shows exactly how operands are reassembled.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips.h`
- Purpose: public top-level backend header exposing MIPS pass factories, selector creation, and a few opcode classification macros.
- Important symbols/configuration: macros `IsMFLOMFHI` and `IsDIVMULT`; declarations for passes such as `createMicroMipsSizeReducePass`, `createMipsDelaySlotFillerPass`, `createMipsExpandPseudoPass`; pass initializers for legacy registration.
- Dependencies: includes `MipsMCTargetDesc.h` and `llvm/Target/TargetMachine.h`; consumers depend on generated `Mips::` opcode enums and pass implementations across the target.
- Integration role: central declaration point used by backend components to construct and register MIPS-specific passes and the GlobalISel instruction selector.
- Risks: macro-based classification is untyped and easy to misuse; visible duplicate forward declaration of `MipsTargetMachine` suggests minor header hygiene debt.
- Study notes: use this as the index of backend passes and cross-reference each factory to the implementation file.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips.td`
- Purpose: top-level TableGen entry point for the MIPS target, including feature modeling, predicate composition, processor definitions, and inclusion of subordinate `.td` files.
- Important symbols/configuration: `PredicateControl`, `AdditionalRequires`, the long list of `SubtargetFeature`s (`FeatureMips32r2`, `FeatureMicroMips`, `FeatureMips16`, `FeatureVirt`, etc.), predicate defs like `IsPTR64bit`, `UseCompactBranches`, `Proc`/processor models, and target objects `MipsAsmParser`, `MipsAsmWriter`, `Mips`.
- Dependencies: includes `Target.td` and pulls in the core backend TD files (`MipsRegisterInfo.td`, `MipsInstrInfo.td`, calling conv, register banks, combine, schedules, pfm counters).
- Integration role: this is the root of generated target metadata. It defines the feature lattice that all instruction predicates in microMIPS/MIPS16 TD files rely on.
- Risks: feature inheritance is dense and cumulative, so accidental changes can alter large predicate sets; `PredicateControl` makes predicate composition flexible but can hide where a final `Predicates` list comes from.
- Study notes: understand this file before reading instruction defs; most `ISA_*` and mode predicates used elsewhere are grounded in the feature graph here.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.cpp`
- Purpose: Mips16-specific frame lowering implementation for prologue/epilogue emission and callee-save policy.
- Important symbols/configuration: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `hasReservedCallFrame`, `determineCalleeSaves`; uses `Mips16InstrInfo::makeFrame/restoreFrame`; FP uses `S0` as frame pointer copy.
- Dependencies: depends on `Mips16InstrInfo`, `MipsRegisterInfo`, `MipsSubtarget`, `CFIInstBuilder`, and `MachineFrameInfo`.
- Integration role: translates generic frame info into Mips16 save/restore instructions and DWARF CFI updates; deliberately suppresses generic callee-save spill/restore because the compressed `save`/`restore` instructions cover that work.
- Risks: comments and code assume Mips16-specific save/restore semantics; epilogue comment assumes stack size multiple of 8 but there is no local check; `determineCalleeSaves` forces `S2` save based on reserved-reg state, which is easy to overlook when debugging hard-float behavior.
- Study notes: pair this with `Mips16InstrInfo.cpp` because the real stack adjustment instruction selection lives there.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.h`
- Purpose: declares the `Mips16FrameLowering` specialization.
- Important symbols/configuration: overrides for prologue/epilogue emission, callee-save spill/restore hooks, reserved call frame decision, and callee-save determination.
- Dependencies: inherits from `MipsFrameLowering`.
- Integration role: backend interface boundary used by subtarget construction and codegen passes needing frame-lowering behavior.
- Risks: header is thin, so most behavioral understanding requires the `.cpp`; interface overrides imply Mips16 intentionally diverges from generic MIPS frame logic.
- Study notes: use as the method map when navigating frame-related call sites.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloat.cpp`
- Purpose: module pass that patches Mips16 hard-float interoperability by inserting return helpers and generating asm stubs for calls/functions crossing Mips16/Mips32 FP ABI boundaries.
- Important symbols/configuration: `Mips16HardFloat` pass, `FPReturnVariant`, `FPParamVariant`, `whichFPReturnVariant`, `whichFPParamVariantNeeded`, `swapFPIntParams`, `assureFPCallStub`, `createFPFnStub`, `fixupFPReturnAndCall`; attributes like `"mips16_fp_stub"`, `"nomips16"`, `"__Mips16RetHelper"`, `"saveS2"`.
- Dependencies: uses IR-level mutation (`ModulePass`, `CallInst`, `InlineAsm`, `Function::addFnAttr`), `TargetPassConfig` for target access, and target-machine endianness/PIC mode.
- Integration role: compensates for Mips16’s inability to directly execute FP register move sequences while still obeying ABI conventions for float/double and complex returns/parameters.
- Risks: logic is string- and attribute-driven, emits raw inline asm, and is sensitive to endian/PIC details; helper/stub naming conventions are ABI contracts rather than type-safe APIs; comments note inherited GCC-style complexity and incomplete PIC handling migration.
- Study notes: follow the pipeline in order: detect signatures, patch returns/calls, synthesize call stubs, synthesize function entry stubs. The helper naming scheme is central.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.cpp`
- Purpose: defines a small lookup table for predefined runtime/helper function FP signatures used by Mips16 hard-float support.
- Important symbols/configuration: `PredefinedFuncs[]` and `findFuncSignature`.
- Dependencies: tied to `Mips16HardFloatInfo.h`; uses plain `strcmp`.
- Integration role: lets lowering/stub generation recognize known libc/compiler-rt style helper names without reconstructing signatures from IR prototypes alone.
- Risks: linear search is fine at current size but entirely manual; table incompleteness directly means missed stub/saveS2 decisions.
- Study notes: treat this as an exceptions list for runtime functions the rest of the hard-float machinery special-cases.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16HardFloatInfo.h`
- Purpose: shared type definitions for Mips16 hard-float signature classification.
- Important symbols/configuration: enums `FPReturnVariant`, `FPParamVariant`; structs `FuncSignature`, `FuncNameSignature`; declarations for `PredefinedFuncs` and `findFuncSignature`.
- Dependencies: consumed by Mips16 lowering and hard-float passes.
- Integration role: provides the compact ABI vocabulary used across IR-level hard-float helper logic.
- Risks: enum space only models a narrow set of ABI-relevant signatures; anything outside these predefined forms needs different handling elsewhere.
- Study notes: read this before `Mips16HardFloat.cpp` and `Mips16ISelLowering.cpp` to decode the helper/stub naming logic.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelDAGToDAG.cpp`
- Purpose: Mips16-specific DAG-to-DAG instruction selector customization layered on top of generic MIPS ISel.
- Important symbols/configuration: `runOnMachineFunction`, `selectMULT`, `initGlobalBaseReg`, `processFunctionAfterISel`, `selectAddr/selectAddr16/selectAddr16SP`, `trySelect`; factory `createMips16ISelDag`.
- Dependencies: builds machine nodes with `CurDAG`, depends on `MipsMachineFunction` global base register state, Mips16 opcodes like `Mflo16`, `LiRxImmX16`, `AddiuRxPcImmX16`.
- Integration role: activates only in Mips16 mode, handles address decomposition, multiplies producing HI/LO results, and late initialization of the global base register for PIC-style flows.
- Risks: address selection has many special cases and returns `false` for some symbol forms to force other handling; `initGlobalBaseReg` assumes a specific instruction sequence and register class; helper `initMips16SPAliasReg` is declared in the header but not defined/used here.
- Study notes: focus on `selectAddr` first; it captures most nontrivial Mips16 selection policy beyond autogenerated patterns.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelDAGToDAG.h`
- Purpose: declaration of the Mips16 DAG selector and its legacy wrapper.
- Important symbols/configuration: methods for custom multiply selection, address selection, post-isel processing, and global-base-register initialization.
- Dependencies: inherits from `MipsDAGToDAGISel`.
- Integration role: interface point between target machine setup and the Mips16-specific selector implementation.
- Risks: visible declaration `initMips16SPAliasReg` has no implementation in the provided source, so it is either defined elsewhere or dead API surface.
- Study notes: use this as the index for where Mips16 diverges from base MIPS instruction selection.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.cpp`
- Purpose: Mips16-specific target lowering customization, especially for atomics, conditional pseudo expansion, and hard-float call helper selection.
- Important symbols/configuration: constructor actions (`LibCall` for many atomics, `Expand` for `ROTR`/`BSWAP`), `DontExpandCondPseudos16` flag, helper tables `Mips16IntrinsicHelper`, `getMips16HelperFunctionStubNumber`, `getMips16HelperFunction`, `getOpndList`, and custom inserters `emitSel16`/`emitSelT16`/`emitSeliT16` plus `emitFEXT_*`.
- Dependencies: uses `Mips16HardFloatInfo`, `MipsMachineFunction`, `MipsTargetMachine`, generic lowering hooks, and many Mips16 pseudo opcodes.
- Integration role: shapes lowering decisions that cannot be expressed purely in TableGen, including hard-float stub routing and expansion of conditional select/test pseudos into explicit CFG and compare/branch sequences.
- Risks: hard-float helper selection is table/name based and intentionally mirrors GCC conventions; custom inserters mutate CFG by splicing blocks and PHIs, so correctness depends on exact operand ordering in the pseudos; tail-call optimization is unconditionally disabled.
- Study notes: there are two distinct concerns here: ABI helper routing in `getOpndList`, and pseudo expansion in `EmitInstrWithCustomInserter`. Read them separately.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.h`
- Purpose: declaration of the Mips16-specific `TargetLowering`.
- Important symbols/configuration: overrides for misaligned access policy, custom inserter, tail-call eligibility, operand-list construction, and helper methods for Mips16 hard-float/cfg-expansion support.
- Dependencies: inherits from `MipsTargetLowering`.
- Integration role: defines the lowering surface Mips16 uses to override generic MIPS behavior.
- Risks: many private helpers encode ABI and pseudo-expansion conventions; changes in pseudo operand layout must stay synchronized with the `.cpp`.
- Study notes: useful as a checklist of Mips16 lowering extension points.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrFormats.td`
- Purpose: TableGen format definitions for Mips16 instruction encodings, including 16-bit base forms and 32-bit `EXTEND` forms.
- Important symbols/configuration: core classes `MipsInst16_Base`, `MipsInst16`, `MipsInst16_32`, `MipsInst16_EXTEND`, `MipsPseudo16`; format families `FI16`, `FRI16`, `FRR16`, `FRRI16`, `FRRR16`, `FSHIFT16`, `FEXT_*`, `FJAL16`, `FI8_SVRS16`.
- Dependencies: used by higher-level Mips16 instruction-definition TD files; all forms default to predicate `InMips16Mode`.
- Integration role: this is the bit-layout vocabulary that concrete Mips16 instruction defs instantiate to produce encodings and assembly behavior.
- Risks: bit slicing is dense and easy to break; there is an inline comment questioning `FI8_MOVR3216` field widths, which is a visible maintenance concern.
- Study notes: map each class name to its wire encoding pattern first; later instruction defs become much easier to read once these format primitives are familiar.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.cpp`
- Purpose: Mips16 implementation of `TargetInstrInfo`, covering copies, stack loads/stores, frame save/restore helpers, pseudo expansion, branch analysis helpers, and large-immediate address materialization.
- Important symbols/configuration: `copyPhysReg`, `storeRegToStack`, `loadRegFromStack`, `expandPostRAPseudo`, `getOppositeBranchOpc`, `makeFrame`, `restoreFrame`, `adjustStackPtr`, `loadImmediate`, `validImmediate`, `AddiuSpImm`; helper `addSaveRestoreRegs`.
- Dependencies: relies on `Mips16RegisterInfo`, frame info, register scavenging, many concrete Mips16 opcodes (`Save16`, `RestoreX16`, `MoveR3216`, `LwConstant32`, etc.).
- Integration role: operational backend support for Mips16 code emission after instruction selection, especially stack frame management and branch/pseudo cleanup.
- Risks: `isLoadFromStackSlot`/`isStoreToStackSlot` are stubbed to always return 0, so stack-slot recognition optimizations are absent; large-immediate stack/address materialization is register-pressure sensitive and uses ad hoc save/restore of temporary registers; several paths `llvm_unreachable` on unsupported cases.
- Study notes: `makeFrame`/`restoreFrame` explain the compressed save/restore protocol used by `Mips16FrameLowering`; `loadImmediate` is the most intricate routine and worth tracing carefully.

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrInfo.h`
- Purpose: declaration of the Mips16 `InstrInfo` specialization.
- Important symbols/configuration: public APIs for register copy, stack spill/reload, frame construction/restoration, stack adjustment, immediate materialization, branch inversion, and immediate validation; static helper `validSpImm8`.
- Dependencies: inherits from `MipsInstrInfo`, owns `Mips16RegisterInfo RI`.
- Integration role: exposes the Mips16-specific instruction utility layer consumed by frame lowering, lowering, and post-RA codegen.
- Risks: header advertises many backend-specific helpers, so opcode/operand convention changes must stay synchronized with clients; some semantics such as `loadImmediate` replacement register behavior are subtle and only fully documented in comments.
- Study notes: pair each declaration with its implementation in the `.cpp`; the most important cross-file consumers in this subset are `Mips16FrameLowering.cpp` and `Mips16ISelLowering.cpp`.
