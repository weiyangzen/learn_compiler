## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.cpp`
- Purpose: implements `PPCMCCodeEmitter`, turning `MCInst` operands into encoded bits plus `MCFixup` records for linker/assembler resolution.
- Important symbols: `addFixup` centralizes PPC fixup creation and PC-relative marking; branch helpers (`getDirectBrEncoding`, `getCondBrEncoding`, absolute variants) choose relocation kinds; `getImmEncoding<Fixup>` and displacement encoders handle half16/DS/DQ/34-bit forms; `getTLSRegEncoding`/`getTLSCallEncoding` emit TLS sequence hints; `isNoTOCCallInstr` recognizes call opcodes needing NOTOC relocation.
- Dependencies: relies on generated `getBinaryCodeForInstr` from `PPCGenMCCodeEmitter.inc`, fixup enums from `PPCFixupKinds.h`, register remapping via `PPC::getRegNumForOperand`, target triple/subtarget info, and endian helpers.
- Integration role: this is the MC-layer encoding boundary used by asm/object emission; `encodeInstruction` writes 4-byte or 8-byte encodings in target endianness and cooperates with XCOFF prefixed-instruction handling via `isPrefixedInstruction`.
- Risks: many paths are assertion-heavy (`llvm_unreachable`, alignment asserts, specifier asserts), so unexpected operand shapes or new opcodes can fail hard in debug builds; fixup byte offsets vary with endianness, making relocation-field bugs easy to introduce; 8-byte prefixed instructions are emitted as two 32-bit words with fixed high/low ordering.
- Study notes: pay attention to 34-bit PC-relative handling, which explicitly distinguishes plain symbol refs, symbol-plus-constant, and fully known immediates; TLS handling uses `fixup_ppc_nofixup` as a relocation-sequence marker rather than data patching.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.h`
- Purpose: declares the PPC MC code emitter interface and the operand/fixup encoding helpers used by TableGen-generated encoder code.
- Important symbols: constructor caches `MCInstrInfo`, `MCContext`, and `IsLittleEndian`; helper methods mirror the `.cpp` encoders for branches, immediates, displacements, TLS, CR masks, and VSR pair encoding.
- Dependencies: subclasses LLVM `MCCodeEmitter`; uses `MCInst`, `MCOperand`, `MCFixup`, `MCSubtargetInfo`, and the generated `getBinaryCodeForInstr`.
- Integration role: header defines the callable surface used by `createPPCMCCodeEmitter` and by the generated emitter include.
- Risks: class stores `const MCContext &`; callers must ensure context lifetime outlives emitter. Template `getImmEncoding` means fixup-kind-specific behavior is split between declaration and TableGen-generated use sites.
- Study notes: `isPrefixedInstruction` and `isNoTOCCallInstr` are ABI/tooling-relevant hooks reused outside plain encoding.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.cpp`
- Purpose: registers nearly all PowerPC MC-layer components: asm info, register/instruction/subtarget info, code emitter, asm backend, streamers, object-target streamers, printer, and instruction analysis.
- Important symbols: `PPC::stripRegisterPrefix` normalizes register spellings for assembly; `PPC::getRegNumForOperand` remaps VSX/Altivec register numbering by operand class; `createPPCMCAsmInfo`, `createPPCMCRegisterInfo`, and `createPPCMCSubtargetInfo` derive target-specific MC defaults; `LLVMInitializePowerPCTargetMC` wires everything into `TargetRegistry`.
- Dependencies: generated `PPCGenInstrInfo.inc`, `PPCGenSubtargetInfo.inc`, `PPCGenRegisterInfo.inc`; ELF/XCOFF streamer and writer classes; `Triple`; MC framework classes.
- Integration role: this is the central target-description bootstrap for all PPC variants (`ppc32`, `ppc32le`, `ppc64`, `ppc64le`), including format-specific target streamers for asm, ELF, XCOFF, and Mach-O.
- Risks: object-format behavior diverges significantly. ELF `.localentry` mutates `st_other` and may implicitly set ABI flags; XCOFF `.tc`/TLS handling is custom; Mach-O target streamer mostly rejects PPC-specific pseudo-ops with `llvm_unreachable`.
- Study notes: `PPCMCInstrAnalysis::evaluateBranch` assumes PC-relative operand is the last operand and computes `Target = Addr + Imm * Size`, so understanding operand typing in generated instruction descriptors matters.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.h`
- Purpose: public MC-target-description header for PPC, exposing factory functions, helper utilities, register/instruction enums, and PPC-specific instruction-flag definitions.
- Important symbols: `stripRegisterPrefix`, `getRegNumForOperand`, object-writer/backend/emitter factories; `isRunOfOnes` / `isRunOfOnes64` compute rotate-mask encodability; `PPCII` defines per-instruction TSFlags such as `Prefixed`, `MemriOp`, `SExt32To64`; register-list macros feed disassembler/register-class tables.
- Dependencies: generated `PPCGenRegisterInfo.inc`, `PPCGenInstrInfo.inc`, `PPCGenSubtargetInfo.inc`; LLVM bit-manipulation helpers.
- Integration role: shared low-level contract between MC encoder/decoder, streamer, assembler backend, and generated target tables.
- Risks: heavy macro use can obscure ownership and duplicate definitions (`PPC_REGS0_7` appears twice); TSFlag bit layout must stay consistent with TableGen sources.
- Study notes: helper predicates `isVFRegister`, `isVRRegister`, `isDMRROWpRegister` are small but critical for operand-number remapping and register-class-sensitive encoding.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.cpp`
- Purpose: implements semantic transforms on PPC branch predicates.
- Important symbols: `InvertPredicate` maps each condition to its logical inverse, including hint-preserving plus/minus variants; `getSwappedPredicate` adjusts predicates for operand-swapped comparisons.
- Dependencies: `PPCPredicates.h` enum values and `llvm_unreachable`.
- Integration role: supports branch/cmp canonicalization without needing ad hoc BO/BI bit manipulation at call sites.
- Risks: exhaustive `switch`es mean new predicate enum members must be updated here or debug builds will hit `llvm_unreachable`.
- Study notes: bit-predicate forms (`PRED_BIT_SET`, `PRED_BIT_UNSET`) are invertible but explicitly invalid for swap transformation.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.h`
- Purpose: defines the PPC branch predicate encoding model and helper accessors.
- Important symbols: `enum Predicate` stores `(BI << 5) | BO` encodings plus special bit predicates; `BranchHintBit` isolates taken/non-taken hint bits; inline helpers split and recombine condition and hint portions.
- Dependencies: standalone header, intentionally `#undef PPC` twice to avoid namespace macro collisions from host toolchains/generated code.
- Integration role: shared predicate vocabulary for branch lowering, analysis, and transformation code.
- Risks: representation packs hint bits into the same integer as the condition, so direct equality tests must account for hint-preserving variants.
- Study notes: `PRED_SPE` aliases `PRED_GT`, documenting SPE compare semantics without inventing a distinct encoding.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCTargetStreamer.h`
- Purpose: declares PPC-specific target-streamer extension points on top of `MCTargetStreamer`.
- Important symbols: virtual hooks `emitTCEntry`, `emitMachine`, `emitAbiVersion`, `emitLocalEntry`.
- Dependencies: `PPCMCAsmInfo.h` for `PPCMCExpr::Specifier`, MC streamer/expr types.
- Integration role: common interface implemented differently for asm, ELF, XCOFF, and Mach-O in `PPCMCTargetDesc.cpp`.
- Risks: default virtual methods are no-ops, so unsupported directives can silently disappear unless a concrete streamer overrides them.
- Study notes: the header is intentionally minimal; most semantics live in format-specific subclasses.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFObjectWriter.cpp`
- Purpose: maps PPC MC fixups/specifiers to XCOFF relocation types and encoded sign/size fields.
- Important symbols: `PPCXCOFFObjectWriter::getRelocTypeAndSignSize` handles `fixup_ppc_half16`, DS/DQ variants, branch relocations, and `FK_Data_4`/`FK_Data_8`; `SignBitMask` models assembler-style signedness tagging.
- Dependencies: PPC fixup enums, `PPCMCAsmInfo` specifiers, XCOFF relocation constants, `MCXCOFFObjectTargetWriter`.
- Integration role: final object-file relocation selection for PPC-on-XCOFF, especially TOC and AIX TLS relocations.
- Risks: unsupported fixup/specifier combinations call `report_fatal_error` or `llvm_unreachable`; comments note sign-bit behavior is based on incomplete AIX assembler understanding, so compatibility edges may remain.
- Study notes: DS/DQ relocations reject PC-relative use explicitly, and branch relocations encode logical 26-bit offsets even though the instruction field is 24 bits due to alignment.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFStreamer.cpp`
- Purpose: customizes XCOFF object emission so prefixed 8-byte instructions do not cross 64-byte boundaries.
- Important symbols: `emitInstruction` checks `PPCMCCodeEmitter::isPrefixedInstruction`; `emitPrefixedInstruction` uses `emitCodeAlignment(Align(64), &STI, 4)` to insert at most one 4-byte nop before emitting the instruction.
- Dependencies: `PPCMCCodeEmitter`, `MCXCOFFStreamer`, assembler/emitter interfaces.
- Integration role: object-streaming safeguard for POWER prefixed instructions under XCOFF; this is format-specific layout logic, not generic encoding logic.
- Risks: alignment is best-effort up to 4 bytes, so non-alignable cases are intentionally left unadjusted; behavior depends on fragment boundaries created by prior emission.
- Study notes: the file’s opening comment explains the architectural constraint clearly: 8-byte instructions may not straddle a 64-byte boundary.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFStreamer.h`
- Purpose: declares the PPC-specific XCOFF streamer and factory.
- Important symbols: override of `emitInstruction`, private `emitPrefixedInstruction`, and `createPPCXCOFFStreamer`.
- Dependencies: `MCXCOFFStreamer`, `MCAsmBackend`, `MCObjectWriter`, `MCCodeEmitter`, `Triple`.
- Integration role: header surface consumed by target registration and XCOFF streamer creation in the MC target description.
- Risks: custom behavior is hidden behind normal `MCStreamer` use, so callers may not realize XCOFF emission has stricter prefixed-instruction layout policy.
- Study notes: the header is small; the important logic is entirely in the implementation.

## `sources/llvm-project/llvm/lib/Target/PowerPC/P10InstrResources.td`
- Purpose: auto-generated TableGen scheduling/resource model fragment for POWER10, mapping visible instructions to `InstRW` resource/latency bundles.
- Important symbols/configuration: resources are expressed through `P10W_*` units (`BF`, `BR`, `CY`, `DF`, `DV`, `DX`, `F2`, `FX`, `LD`, `ST`, `PM`, `MM`, `MU`, `SX`, `vMU`) plus dispatch tags like `P10W_DISP_ANY`, `P10W_DISP_EVEN`, `P10W_DISP_PAIR`; many instructions have special cracked/expanded forms with multi-resource sequences.
- Dependencies: TableGen instruction names from PPC instruction definitions and scheduling resource definitions declared elsewhere.
- Integration role: feeds the POWER10 `SchedModel`, affecting machine scheduling, latency modeling, and throughput decisions for codegen.
- Risks: the file is generated, so local hand edits are wrong by design; correctness depends on consistent instruction naming across TableGen sources. Multi-piece encodings such as prefixed loads/stores, branch+TOC pseudos, and cracked record forms are easy places for model drift.
- Study notes: visible mappings show POWER10 modeling is explicit and granular, including branch-call pseudos, MMA ops, prefixed loads/stores, hash/ROP-protection instructions, and cracked variants that separate ALU/load/store pieces.

## `sources/llvm-project/llvm/lib/Target/PowerPC/P9InstrResources.td`
- Purpose: TableGen scheduling/resource model fragment for POWER9, with extensive commentary describing superslice/slice execution structure and mapping instruction groups onto those resources.
- Important symbols/configuration: resources include `P9_ALU_*`, `P9_DP_*`, `P9_PM_*`, `P9_LS_*`, `P9_DIV_*`, `P9_DFU_*`, `P9_CY_*`, execution pipelines (`IP_EXEC*`, `IP_AGEN_1C`) and dispatch slots (`DISP_*`); many groups use `instregex` to cover instruction families compactly.
- Dependencies: PPC instruction names and scheduling resource definitions from other `.td` files.
- Integration role: provides the POWER9 scheduler model used by instruction scheduling and cost modeling; unlike P10, this file contains detailed human-authored architectural rationale.
- Risks: regex-based coverage is compact but can miss or accidentally overmatch renamed instructions; many special cracked/restricted combinations encode dispatch subtleties that are easy to regress when adding opcodes. Unsupported instructions are explicitly marked with `let Unsupported = 1`.
- Study notes: useful file for understanding backend performance intent. It documents when operations can run in parallel versus sequentially, and when dispatch width, not execution latency, is the real limiter.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPC.h`
- Purpose: top-level backend interface header for the PPC target, exposing pass factories, MC lowering entry points, and PPC-specific machine operand target flags.
- Important symbols: numerous `create*Pass` and `initialize*Pass` declarations, `LowerPPCMachineInstrToMCInst`, `LowerPPCMachineOperandToMCOperand`; `PPCII::TOF` enumerates relocation/operand flags like `MO_PLT`, `MO_PCREL_FLAG`, `MO_GOT_TLSGD_PCREL_FLAG`, `MO_LO`, `MO_HA`, TLS variants, and combined direct flags.
- Dependencies: LLVM codegen/pass infrastructure and PPC target-machine/subtarget classes declared elsewhere.
- Integration role: bridge between mid/back-end passes and the MC layer; the target operand flags directly shape emitted relocation modifiers and fixups.
- Risks: comments explicitly warn PPC cannot fit its operand flags into the generic 12-bit target-flag space, so combined flags are enumerated individually rather than OR-composed. Consumers must treat them as distinct values.
- Study notes: this header is a roadmap to PPC-specific codegen stages; the operand-flag enum is especially relevant when tracing how MachineOperands become assembly modifiers and MC expressions.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPC.td`
- Purpose: top-level TableGen description for the PowerPC target: subtarget features, predicates, processor models, relation maps, parser/printer config, and target definition.
- Important symbols/configuration: large feature set (`FeatureVSX`, `FeatureP10Vector`, `FeaturePrefixInstrs`, `FeaturePCRelativeMemops`, `FeatureMMA`, AIX/TLS/function-level features, fusion flags); predicate defs (`IsPPC64`, `HasVSX`, `PrefixInstrs`, etc.); `ProcessorFeatures` staged inheritance for P7/P8/P9/P10/P11/future; processor model declarations; relation maps like `getRecordFormOpcode` and `getAltVSXFMAOpcode`.
- Dependencies: includes LLVM `Target.td`, PPC register/schedule/calling-convention/pfm files, and generated downstream consumers such as asm writers/parsers and MC helpers.
- Integration role: central declarative source from which much of the PPC backend is generated, including instruction predicates, feature gating, processor selection, scheduling hookups, and target identity.
- Risks: feature inheritance is intentionally layered; adding a new CPU or ISA flag in the wrong list changes many processors implicitly. Some “features” are really codegen-policy switches (`FeatureAIXLocalExecTLS`, `FeaturePredictableSelectIsExpensive`), so semantic and performance behavior are mixed in the same mechanism.
- Study notes: the file clearly separates architectural capability, OS/ABI policy, and implementation-specific tuning. For prefixed/PC-relative work, the key path is `FeatureISA3_1` -> `FeaturePrefixInstrs` -> `FeaturePCRelativeMemops` -> processor feature lists such as `P10Features`.
