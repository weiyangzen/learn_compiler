## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.cpp`
- Purpose: implements MIPS target-streamer behavior for three output modes: base no-op/default logic (`MipsTargetStreamer`), textual assembly emission (`MipsTargetAsmStreamer`), and ELF object emission (`MipsTargetELFStreamer`).
- Important symbols/configuration: `RoundSectionSizes` hidden CLI option; `GPReg` state for PIC/context-pointer directives; `ModuleDirectiveAllowed` gate; `ABI`/`ABIFlagsSection`; saved procedure metadata (`GPRInfoSet`, `FPRInfoSet`, `FrameInfoSet`); feature helpers `isMicroMips()` and `isMips32r6()`.
- Core logic: helper emitters (`emitR*`, `emitAddu`, `emitDSLL`, `emitNop`, delay-slot emission) centralize MCInst construction; large-offset load/store helpers synthesize `lui` + `addu` + final memory op; `.cplocal/.cpload/.cprestore/.cpsetup/.cpreturn` expand differently by ABI/PIC mode; ELF streamer sets/updates MIPS ELF `e_flags`, emits `.pdr`, `.MIPS.abiflags`, option records, and reloc/fixup payloads for GP/TP/DTP-relative values.
- Dependencies/integration: tightly coupled to LLVM MC layer (`MCStreamer`, `MCAssembler`, `MCELFStreamer`, `MCSymbolELF`, `MCSpecifierExpr`), MIPS ABI/feature metadata (`MipsABIInfo`, `MipsABIFlagsSection`, `MipsBaseInfo`), and `MipsELFStreamer` for deferred reloc/option record work.
- Risks/study notes: constructor/destructor split for ELF flags is explicitly called a hack and depends on later ABI initialization; many base virtuals are intentional no-ops, so behavior lives only in derived streamers; `.module` validity is stateful and easy to break via `forbidModuleDirective()`; PIC expansion differs sharply across O32 vs N32/N64; section-size rounding is verification-oriented and changes object layout.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.h`
- Purpose: declares the MIPS target-streamer API and the two concrete backends used here: assembly-text and ELF-object streamers.
- Important symbols/configuration: virtual directive hooks for `.set`, `.module`, PIC helpers, frame/mask directives, and GP/TP/DTP-relative data; helper instruction builders (`emitR`, `emitRRR`, `emitStoreWithImmOffset`, etc.); ABI state via `std::optional<MipsABIInfo> ABI` and `MipsABIFlagsSection ABIFlagsSection`.
- Dependencies: inherits from `MCTargetStreamer`; relies on LLVM MC types (`MCStreamer`, `MCELFStreamer`, `MCRegister`, `MCExpr`, `MCSubtargetInfo`) and MIPS ABI metadata headers.
- Integration role: this is the interface between the MIPS assembler/parser/printer layer and actual emission backends; callers can drive directives uniformly while format-specific subclasses decide whether to print syntax, emit fixups, or mutate ELF metadata.
- Risks/study notes: `getABI()` asserts if `ABI` was never initialized; `setPic()` is a no-op except in ELF streamer; `ModuleDirectiveAllowed` is mutable global state on the streamer instance; many semantics depend on subclass override presence rather than the base declaration alone.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsWinCOFFObjectWriter.cpp`
- Purpose: defines COFF relocation selection for MIPS/Windows object emission.
- Important symbols/configuration: `MipsWinCOFFObjectWriter` derives from `MCWinCOFFObjectTargetWriter`; constructor hardcodes `COFF::IMAGE_FILE_MACHINE_R4000`; `getRelocType()` maps LLVM fixup kinds to MIPS COFF relocation constants.
- Dependencies: uses `MipsFixupKinds.h`, `MipsMCTargetDesc.h`, COFF constants, `MCFixup`, `MCValue`, `MCAsmBackend`, and `MCContext`.
- Integration role: provides the target-specific relocation policy consumed by generic COFF object writing when MIPS MC code emits fixups.
- Risks/study notes: support is intentionally narrow; any unhandled fixup reports `"unsupported relocation type"` and falls back to `IMAGE_REL_MIPS_REFWORD`, so adding new MIPS fixups requires updating this switch.

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsWinCOFFStreamer.cpp`
- Purpose: supplies the factory for a MIPS COFF streamer.
- Important symbols/configuration: `MipsWinCOFFStreamer` is just a thin subclass of `MCWinCOFFStreamer`; `createMipsWinCOFFStreamer()` wires together context, asm backend, code emitter, and object writer.
- Dependencies: generic MC COFF infrastructure plus `MipsMCTargetDesc.h`.
- Integration role: registration/factory glue so the MIPS target can instantiate a COFF-capable streamer without custom behavior.
- Risks/study notes: no MIPS-specific overrides exist here, so all target specificity must come from the backend/emitter/object-writer stack, not the streamer class itself.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrFormats.td`
- Purpose: defines TableGen encoding-format classes for microMIPS32r6 instructions, mostly at the bitfield/layout level.
- Important symbols/configuration: `MMR6Arch` stamps `Arch = "micromipsr6"` and decoder namespace defaults; `MMDecodeDisambiguatedBy` routes ambiguous encodings to `MicroMipsR6_Ambiguous`; the bulk of the file is reusable format classes for 16-bit and 32-bit encodings (`ARITH_FM_MMR6`, `PCREL19_FM_MMR6`, `POOL32F_*`, DSP/coprocessor/memory forms, etc.).
- Dependencies: depends on preexisting TableGen bases like `MipsR6Inst`, `DecodeDisambiguates`, `FIELD_CMP_COND`; it is consumed by later `.td` files defining actual instructions.
- Integration role: this is the encoding substrate for microMIPS r6 instruction definitions, decoder generation, and assembler/disassembler bit packing.
- Risks/study notes: many encodings are structurally ambiguous and require explicit decoder disambiguation classes; several classes split address/immediate fields into synthetic subfields (`base`, `offset`) that downstream users must match exactly; changes here fan out widely because many instructions reuse the same format class.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrInfo.td`
- Purpose: defines concrete microMIPS32r6 instructions, operands, aliases, pseudo-instructions, selection patterns, and metadata for asm/parser/isel/disassembly.
- Important symbols/configuration: custom branch operand types (`brtarget21_mm`, `brtarget26_mm`, `brtargetr6`, `brtarget_lsl2_mm`); paired `_ENC` encoding classes and `_DESC` semantic/assembly-description classes; massive final `def` block binding encoding + description + ISA predicates like `ISA_MICROMIPS32R6`, `R6MMR6Rel`, `StdMMR6Rel`; numerous aliases (`nop`, `jal`, `rdhwr`, immediate logic shorthands).
- Dependencies: builds directly on `MicroMips32r6InstrFormats.td` plus many preexisting MIPS TableGen abstractions (`ArithLogicR`, `BRANCH_DESC_BASE`, `HARDFLOAT`, `MipsPat`, `PseudoSE`, register operands, DAG ops).
- Integration role: central source of truth for generated microMIPS r6 assembler, disassembler, instruction selection patterns, and opcode metadata.
- Risks/study notes: encoding/description pairing is manual and repetitive, so drift is a maintenance hazard; many branches rely on `DecodeDisambiguates` or `MMDecodeDisambiguatedBy`; several instructions annotate side effects, delay-slot behavior, RA defs, or FCR31 usage, all of which affect codegen correctness; comments call out known spec tension, e.g. `SSNOP_MMR6` should be rejected for strict R6 assemblers but is still defined.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrFormats.td`
- Purpose: defines TableGen encoding-format classes for microMIPS DSP ASE instructions.
- Important symbols/configuration: `MMDSPInst` sets DSP-specific predicates (`HasDSP`, `InMicroMips`), base opcode string, arch `"mmdsp"`, and decoder namespace `"MicroMips"`; `MMDSPInstAlias` mirrors that for aliases; the remainder are reusable instruction layout classes (`POOL32A_*`, `POOL32S_*`, `POOL32I_*`) covering 2R/3R/accumulator/immediate/shift/memory/branch forms.
- Dependencies: relies on generic MIPS instruction/TableGen bases and DSP predicates already defined elsewhere.
- Integration role: low-level encoding library used by `MicroMipsDSPInstrInfo.td` to build the actual DSP instruction set.
- Risks/study notes: DSP encodings heavily reuse accumulator fields and packed subword immediates, so field naming matters; predicate defaults mean these formats are unusable outside microMIPS+DSP contexts unless a consumer overrides them.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrInfo.td`
- Purpose: defines concrete microMIPS DSP instructions across DSP rev1/rev2/rev3, including encodings, semantic descriptions, aliases, and some DAG patterns.
- Important symbols/configuration: large `_ENC` inventory for saturating arithmetic, dot-product, extract, shift, pack, compare, DSP control, and branch ops; `_DESC` bases attach operand lists, asm strings, LLVM intrinsic mappings (`int_mips_*`), and special defs/uses such as `DSPOutFlag20/22/23`, `DSPPos`, `DSPEFI`; final `def` set gates instructions with `DspMMRel`, `ISA_DSPR2`, `ISA_DSPR3`, or `ISA_MICROMIPS32_NOT_MIPS32R6`.
- Dependencies: consumes format classes from `MicroMipsDSPInstrFormats.td` and many generic DSP description bases/pattern operators defined elsewhere.
- Integration role: source of generated assembler/disassembler/codegen support for the microMIPS DSP ASE, including control-register effects and intrinsic lowering hooks.
- Risks/study notes: side-effect modeling is significant here because many ops define hidden DSP status/overflow/position registers; revision gating matters because similarly named ops appear across DSP rev levels; alias coverage is sparse, so most semantics are explicit instruction defs rather than shorthand syntax.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFPU.td`
- Purpose: defines microMIPS floating-point instructions outside the r6-specific file, including arithmetic, conversions, comparisons, loads/stores, conditional moves, fused multiply-add family, and patterns.
- Important symbols/configuration: multiclasses `ADDS_MMM`, `ABSS_MMM`, `C_COND_MM`; split decoder namespaces for 32-bit microMIPS vs FP64 (`"MicroMips"` vs `"MicroMipsFP64"` or `"Mips64"` in some load/store cases); pervasive `mayRaiseFPException` and `Uses = [FCR31]`; separate D32 vs D64 forms reflect the FGR_32/FGR_64 register models.
- Dependencies: builds on generic floating-point TableGen helpers (`ADDS_FT`, `ABSS_FT`, `MFC1_FT`, `C_COND_FT`, pattern multiclasses) and the base microMIPS format classes.
- Integration role: drives generated FPU opcode tables, decoding namespaces, and selection patterns for scalar FP on microMIPS, especially the split between paired-32-bit and full-64-bit register file modes.
- Risks/study notes: decoder namespace switches are easy to overlook and are critical for D32/D64 disambiguation; many instructions are excluded on MIPS32r6 (`ISA_MICROMIPS32_NOT_MIPS32R6`), so the file mixes architecture generations; comments note a workaround for compare instructions hardwiring `$fcc0`.

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFormats.td`
- Purpose: defines the core reusable instruction-format classes for the general microMIPS ISA, covering 16-bit and 32-bit encodings and FP/control/memory subformats.
- Important symbols/configuration: `MicroMipsInstBase` and `MicroMipsInst16` establish the common instruction model (`Namespace = "Mips"`, `DecoderNamespace = "MicroMips"`, `EncodingPredicates = [InMicroMips]`, 16-bit `Size = 2`); numerous encoding classes model arithmetic, immediate, branch, jump, memory, LL/SC, FPU, coprocessor, compact-branch, cache/prefetch, synchronization, and special/system instructions.
- Dependencies: relies on generic TableGen `Instruction`, `PredicateControl`, `Format`, and many MIPS-wide predicates/types; downstream `.td` files use these classes to define actual instructions.
- Integration role: foundational encoding vocabulary for the entire non-r6 microMIPS backend, including integer, FP, coprocessor, system, and compact instruction families.
- Risks/study notes: this file encodes many architecturally overloaded formats, so downstream semantic classes must supply the right decoder method/predicates; several fields are intentionally synthetic or partially filled later (`MOVEP_FM_MM16` special rd encoding), which means encoder support outside TableGen is required; any change here has broad blast radius across integer, FP, and DSP microMIPS definitions.
