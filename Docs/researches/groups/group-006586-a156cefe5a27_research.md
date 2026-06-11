## `sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/SparcAsmParser.cpp`
- Purpose: target asm parser from SPARC textual assembly into `MCInst`, including operand parsing, mnemonic validation, pseudo expansion (`SET`, `SETSW`, `SETX`), ASI/prefetch/membar syntax, and TLS/GOT relocation forms.
- Important symbols: `SparcAsmParser`, `SparcOperand`, `matchAndEmitInstruction`, `parseOperand`, `parseMEMOperand`, `parseTailRelocSym`, `adjustPICRelocation`, `validateTargetOperandClass`. Large static register tables back custom register canonicalization and pair/double/quad morphing.
- Dependencies/integration: depends on generated matcher/writer tables from `SparcGenAsmMatcher.inc`, ELF relocation codes, `Sparc::parseSpecifier`, ASI/prefetch searchable tables, and the MC parser framework. Registered by `LLVMInitializeSparcAsmParser()` for `sparc`, `sparcv9`, and `sparcel`.
- Risks: parser behavior is tightly coupled to token sequencing and generated matcher expectations; memory/ASI parsing has special-case rewrites (`%asi` converting `[base+%g0]` to immediate-zero form); `parsePrefetchTag` validates 8-bit values while error text says `0..31`; custom `%rN` parsing uses `RegNo < 31`, so `r31` appears excluded; `parseMEMOperand`’s base-only path passes unset `S/E` locations.
- Study notes: this file is the main reference for accepted SPARC asm surface syntax. It also shows how PIC changes `%hi/%lo` into `%pc*` or `%got*`, and how unavailable mnemonics are rejected before operand parsing to improve diagnostics.

## `sources/llvm-project/llvm/lib/Target/Sparc/CMakeLists.txt`
- Purpose: top-level build wiring for the SPARC backend.
- Important configuration: sets `LLVM_TARGET_DEFINITIONS Sparc.td`, generates matcher/writer/disassembler/register/instr/subtarget/searchable-table outputs, declares `SparcCommonTableGen`, and builds `SparcCodeGen`.
- Dependencies/integration: `SparcCodeGen` links against core LLVM codegen/MC components plus `SparcDesc`, `SparcInfo`, and `TargetParser`; subdirectories add assembler parser, disassembler, MC target description, and target info.
- Risks/study notes: generated `.inc` files are pervasive throughout the backend; changes in `Sparc.td` or searchable tables fan out into asm parsing, printing, disassembly, register info, and subtarget feature logic.

## `sources/llvm-project/llvm/lib/Target/Sparc/DelaySlotFiller.cpp`
- Purpose: post-isel machine pass that fills SPARC architectural delay slots with a safe earlier instruction or inserts `NOP`; also folds some `restore` patterns into the preceding instruction.
- Important symbols: `Filler`, `runOnMachineBasicBlock`, `findDelayInstr`, `delayHasHazard`, `insertDefsUses`, `insertCallDefsUses`, `needsUnimp`, `tryCombineRestoreWithPrevInst`, and helpers `combineRestoreADD/OR/SETHIi`.
- Dependencies/integration: uses `SparcSubtarget` feature hooks (`insertNOPLoad`, `fixAllFDIVSQRT`, `fixTN0009`, `fixTN0013`), `MachineFunctionPass`, and SP opcode knowledge. It invalidates liveness because it reorders instructions.
- Risks: hazard analysis is strictly local and conservative; memory hazard handling is coarse (`sawLoad`/`sawStore`), opcode-range tests rely on enum ordering, and call-delay semantics are hardcoded. `needsUnimp` inserts ABI-related `UNIMP` after call sequences when a structure-return size immediate is present.
- Study notes: useful for understanding SPARC delay-slot legality rules and how LEON errata settings constrain slot filling.

## `sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/CMakeLists.txt`
- Purpose: builds the SPARC MC disassembler library.
- Important configuration: creates `LLVMSparcDisassembler` from `SparcDisassembler.cpp`.
- Dependencies/integration: links `MCDisassembler`, `MC`, `SparcInfo`, and `Support`, and adds the library to the `Sparc` component.
- Study notes: minimal build file; most behavior is table-driven from generated decoder tables.

## `sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/SparcDisassembler.cpp`
- Purpose: converts 32-bit instruction words into `MCInst` for SPARC V8/V9 and little-endian `sparcel`.
- Important symbols: `SparcDisassembler`, register decoder tables for integer/FP/double/quad/coproc/condition/state regs, `DecodeCall`, `DecodeSIMM5`, `DecodeSIMM13`, `DecodeDisp`, `readInstruction32`, `getInstruction`.
- Dependencies/integration: relies on generated `SparcGenDisassemblerTables.inc`, MC decoder utilities, endian-aware instruction fetch, and target registration via `LLVMInitializeSparcDisassembler()`.
- Risks: pair-register decoding differs in strictness (`IntPair` yields `SoftFail` on odd reg numbers, coproc pair does not); quad FP decoder uses `~0U` sentinels for illegal encodings; all instructions are assumed fixed-width 4 bytes.
- Study notes: `getInstruction()` first tries V9/V8-specific tables, then a common table. Symbolic branch/call operands are preferred when `tryAddingSymbolicOperand()` succeeds, otherwise immediates are emitted.

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonFeatures.td`
- Purpose: TableGen feature flags for LEON-specific ISA extensions and errata workarounds.
- Important symbols/configuration: `UMACSMACSupport`, `LeonCASA`, `InsertNOPLoad`, `DetectRoundChange`, `FixAllFDIVSQRT`, `LeonCycleCounter`, `FixTN0009` through `FixTN0013`.
- Dependencies/integration: included by `Sparc.td`; generates subtarget feature bits consumed by `SparcSubtarget`, delay-slot filler, and LEON passes.
- Risks/study notes: features are encoded as boolean target-feature toggles with target-facing option names; many later passes assume these bits imply specific hardware hazards and should stay synchronized with processor definitions.

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.cpp`
- Purpose: LEON-specific machine passes implementing errata workarounds and diagnostics by inserting `NOP`s or reporting problematic code sequences.
- Important symbols: `ErrataWorkaround` with `checkSeqTN0009A/B`, `checkSeqTN0010`, `checkSeqTN0012`, `checkSeqTN0013`; `InsertNOPLoad`; `DetectRoundChange`; `FixAllFDIVSQRT`.
- Dependencies/integration: uses `SparcSubtarget` feature bits, `TargetInstrInfo`, `TargetRegisterInfo`, and SP opcode knowledge. `INITIALIZE_PASS` registers `ErrataWorkaround`.
- Risks: pattern matching often walks across fallthrough blocks only, not arbitrary CFG edges; transformations mutate code while iterating; `DetectRoundChange` only prints to `errs()` and does not hard-fail compilation; `FixAllFDIVSQRT` inserts large blocks of `NOP`s.
- Study notes: this is the concrete execution side of `LeonFeatures.td`; good place to see how hardware errata are modeled as late machine-code rewrites.

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.h`
- Purpose: declarations for LEON-specific machine passes and the small common base class.
- Important symbols: `LEONMachineFunctionPass`, `ErrataWorkaround`, `InsertNOPLoad`, `DetectRoundChange`, `FixAllFDIVSQRT`.
- Dependencies/integration: exposes `SparcSubtarget`, `TargetInstrInfo`, and `TargetRegisterInfo` usage to implementation files; pass IDs are declared here.
- Risks/study notes: `LEONMachineFunctionPass` carries a `UsedRegisters` vector and `LAST_OPERAND` constant, but the visible implementations in this prompt do not use them much, so broader use may live elsewhere.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/CMakeLists.txt`
- Purpose: builds SPARC MC-layer support library.
- Important configuration: creates `LLVMSparcDesc` from asm backend, object writer, inst printer, asm info, code emitter, MC target desc, MC expr, and target streamer sources.
- Dependencies/integration: links `MC`, `SparcInfo`, `Support`, `TargetParser`, and adds to the `Sparc` component.
- Study notes: this library is the shared MC substrate for asm parsing, printing, object emission, and disassembly.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcAsmBackend.cpp`
- Purpose: assembler backend that defines fixup layouts, applies resolved fixups into instruction/data bytes, emits NOP fill, and creates the ELF object writer.
- Important symbols: `adjustFixupValue`, `getFixupKindNumBytes`, `SparcAsmBackend`, `ELFSparcAsmBackend`, `getFixupKind`, `getFixupKindInfo`, `applyFixup`, `writeNopData`.
- Dependencies/integration: uses `SparcFixupKinds.h`, ELF relocation numbers from `Sparc.def`, `MCAsmBackend`, and `createSparcELFObjectWriter`.
- Risks: many fixup encodings assume valid alignment/range and mostly assert rather than diagnose; `applyFixup` ORs bytes into the buffer, so it assumes the fragment starts zeroed; little-endian fixup offsets are remapped manually and must stay consistent with instruction bit layouts.
- Study notes: this file is the low-level map from logical reloc/fixups to encoded bitfields such as `call30`, `WDISP16`, `HI22/LO10`, and 44/64-bit split forms.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcELFObjectWriter.cpp`
- Purpose: maps MC fixups and specifier expressions to ELF relocation types for SPARC objects.
- Important symbols: `SparcELFObjectWriter`, `getRelocType`, `needsRelocateWithSymbol`, `createSparcELFObjectWriter`.
- Dependencies/integration: cooperates with `SparcAsmBackend` and MC ELF object emission; sets ELF machine type based on 32-bit/V8+ vs V9 and marks TLS symbols as `STT_TLS` when TLS relocations are used.
- Risks: relocation selection is partly split between fixup kind and `MCSpecifierExpr`; PIC behavior for `fixup_sparc_call30` and `fixup_sparc_13` is implicit here; only GOT-related relocations are explicitly forced to relocate against symbols.
- Study notes: this is the definitive place for object-file relocation policy, especially TLS and PIC-sensitive call/data relocations.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcFixupKinds.h`
- Purpose: declares SPARC-specific non-generic fixup kinds.
- Important symbols: `Sparc::fixup_sparc_call30`, `Sparc::fixup_sparc_13`, `LastTargetFixupKind`, `NumTargetFixupKinds`.
- Dependencies/integration: consumed by the MC code emitter, asm backend, and ELF object writer.
- Study notes: only two custom fixups are declared here; most other relocation-driven encodings are represented directly as ELF relocation kinds.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcInstPrinter.cpp`
- Purpose: prints `MCInst` as SPARC assembly, including custom aliases and operand formatting.
- Important symbols: `SparcInstPrinter::printInst`, `printSparcAliasInstr`, `printOperand`, `printMemOperand`, `printCCOperand`, `printMembarTag`, `printASITag`, `printPrefetchTag`, `printCTILabel`.
- Dependencies/integration: uses generated `SparcGenAsmWriter.inc`, condition-code helpers from `Sparc.h`, searchable ASI/prefetch tables, and `MCAsmInfo` expression printing.
- Risks: `printGetPCX` is intentionally unimplemented; alias printing depends on exact operand counts/shapes; some relocations print back as `%hi/%lo` aliases instead of distinct `%pc*`/`%got*` spellings because of `SparcMCExpr` naming choices.
- Study notes: V8/V9 syntax differences are handled here, e.g. dropping `%fcc0` for certain V8 compare aliases and using alternate register names in V9.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcInstPrinter.h`
- Purpose: declaration of the SPARC MC instruction printer interface.
- Important symbols: `SparcInstPrinter`, `printSparcAliasInstr`, `printCTILabel`, `printMembarTag`, `printASITag`, `printPrefetchTag`, `getRegisterName`.
- Dependencies/integration: referenced by `SparcMCTargetDesc.cpp`, `SparcAsmPrinter.cpp`, and `SparcTargetStreamer.cpp`.
- Study notes: the header makes clear which operand printers are custom extension points beyond TableGen-generated mnemonic printing.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCAsmInfo.cpp`
- Purpose: defines SPARC ELF assembler syntax/properties and DWARF expression handling.
- Important symbols: `SparcELFMCAsmInfo`, constructor initialization of directives/endianness/pointer size, `getExprForPersonalitySymbol`, `getExprForFDESymbol`, `printSpecifierExpr`.
- Dependencies/integration: used when MC asm info is registered in `SparcMCTargetDesc.cpp`; relies on `MCSpecifierExpr` and `Sparc::getSpecifierName`.
- Risks: V9-only `.xword` and endianness are driven strictly by triple; personality/FDE PC-relative expressions are forced to `R_SPARC_DISP32`, so unwind support depends on object writer understanding that specifier.
- Study notes: this file defines assembler-visible defaults such as comment character `!`, `.half/.word/.xword` directives, and BSS/debug behavior.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCAsmInfo.h`
- Purpose: declaration of SPARC ELF asm-info class and relocation-specifier helpers.
- Important symbols: `SparcELFMCAsmInfo`, `Sparc::parseSpecifier`, `Sparc::getSpecifierName`.
- Dependencies/integration: shared by parser, printer, MC expr handling, and asm info registration.
- Study notes: the specifier parse/print helpers are the textual bridge between `%hi(sym)`-style asm and ELF relocation codes.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCCodeEmitter.cpp`
- Purpose: encodes `MCInst` into 32-bit instruction words and emits relocation/fixup records for symbolic operands.
- Important symbols: `SparcMCCodeEmitter`, `encodeInstruction`, `getMachineOpValue`, `getCallTargetOpValue`, `getBranchTargetOpValue`, `getSImm5OpValue`, `getSImm13OpValue`, and the various branch-target encoders.
- Dependencies/integration: uses generated `SparcGenMCCodeEmitter.inc`, custom fixup kinds, ELF relocation codes, and the asm backend/object writer downstream.
- Risks: several operand paths assume only immediates or `MCSpecifierExpr`; unexpected symbolic expressions hit `llvm_unreachable`. TLS pseudo opcodes have hardcoded “phantom operand” indices whose only purpose is fixup emission, so instruction definitions and emitter code must stay synchronized.
- Study notes: this is where SPARC symbolic operands become concrete fixups such as `WDISP22`, `WDISP19`, `WDISP16`, `WDISP10`, `call30`, and immediate-field relocations.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCExpr.cpp`
- Purpose: maps between textual SPARC relocation modifier names and ELF relocation specifiers.
- Important symbols: `Sparc::getSpecifierName`, `Sparc::parseSpecifier`.
- Dependencies/integration: used by asm parsing, asm printing, and `SparcMCAsmInfo::printSpecifierExpr`.
- Risks: several different relocation kinds intentionally print as the same textual modifier (`PC22`, `GOT22`, `HI22` all map to `"hi"`; similarly for low forms), so round-tripped assembly may not preserve the original spelling.
- Study notes: supports GNU-style aliases like `uhi` and `ulo`, and includes TLS/GOTDATA modifier namespaces.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCTargetDesc.cpp`
- Purpose: registers all SPARC MC-layer components and instantiates generated searchable tables, register info, instr info, and subtarget info.
- Important symbols: searchable-table namespaces `SparcASITag`/`SparcPrefetchTag`, `createSparcMCAsmInfo`, `createSparcV9MCAsmInfo`, `createSparcMCInstrInfo`, `createSparcMCRegisterInfo`, `createSparcMCSubtargetInfo`, and `LLVMInitializeSparcTargetMC`.
- Dependencies/integration: central MC registration point for asm info, code emitter, asm backend, target streamers, subtarget info, register info, and instruction printer across `sparc`, `sparcv9`, and `sparcel`.
- Risks: `createSparcMCSubtargetInfo` forces `Feature64Bit` on 64-bit triples even if the requested CPU feature set omitted it; V9 CFA setup differs from 32-bit by a fixed 2047 stack bias.
- Study notes: if MC-layer behavior seems missing, this is the file that decides whether the target component is even registered.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCTargetDesc.h`
- Purpose: public MC target-description declarations for SPARC.
- Important symbols: factory declarations for MC code emitter/backend/object writer, searchable-table structs for ASI and prefetch tags, and inclusion of generated register/instruction/subtarget enums.
- Dependencies/integration: included across the backend and MC layers as the central SPARC enum/header surface.
- Study notes: the generated enums from this header are the shared opcode/register IDs referenced throughout the code in this subset.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcTargetStreamer.cpp`
- Purpose: SPARC-specific target streamer behavior for emitted assembly/object metadata.
- Important symbols: `getEFlagsForFeatureSet`, `SparcTargetStreamer`, `SparcTargetAsmStreamer::emitSparcRegisterIgnore/Scratch`, `SparcTargetELFStreamer`.
- Dependencies/integration: used by `SparcAsmPrinter` and registered in `SparcMCTargetDesc.cpp`; updates ELF header flags via `MCELFStreamer`.
- Risks: ELF e_flags only reflect `V8Plus`, `VIS`, and `VIS2`; later ISA extensions intentionally do not set flags here, so consumers must not overinterpret ELF flags.
- Study notes: the `.register %reg, #ignore/#scratch` assembly directives are emitted only by the asm streamer path.

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcTargetStreamer.h`
- Purpose: declarations for SPARC target streamers.
- Important symbols: base `SparcTargetStreamer`, `SparcTargetAsmStreamer`, `SparcTargetELFStreamer`.
- Dependencies/integration: subclasses `MCTargetStreamer`; used by MC registration and asm printer.
- Study notes: the interface is intentionally tiny: only `.register` directive emission is exposed beyond generic streaming.

## `sources/llvm-project/llvm/lib/Target/Sparc/Sparc.h`
- Purpose: top-level backend declarations and SPARC condition-code/immediate helper definitions.
- Important symbols: pass factory declarations, `SPCC::CondCodes`, `SPARCCondCodeToString`, and immediate helpers `HI22`, `LO10`, `HIX22`, `LOX10`.
- Dependencies/integration: shared by instruction printer, frame lowering, asm printer, and passes; includes generated opcode/register enums via `SparcMCTargetDesc.h`.
- Risks: immediate helper functions are pure bit slicing with no range validation; condition-code enum values must remain synchronized with TableGen definitions.
- Study notes: this header is the compact semantic glossary for SPARC condition codes and common immediate encodings.

## `sources/llvm-project/llvm/lib/Target/Sparc/Sparc.td`
- Purpose: root TableGen description for the SPARC target: features, processors, parser/writer settings, and included register/instruction/calling-convention/schedule descriptions.
- Important configuration: ISA feature hierarchy (`FeatureV9`, `Feature64Bit`, `FeatureV8Plus`, VIS/UA/OSA/Crypto, LEON features), tuning bits, register-reservation features, `SparcAsmParser`/variant settings, processor definitions, and `Target`/`AsmWriter` declarations.
- Dependencies/integration: drives almost every generated `.inc` file in this backend, including asm matcher/writer, register info, disassembler tables, searchable tables, and subtarget info.
- Risks: processor definitions encode ABI/ISA capability combinations that downstream code assumes are coherent; comments note placeholder LEON processor feature sets and subtle V8/V9/V8+ semantics.
- Study notes: this is the best starting point for understanding feature gating and how target CPUs map to backend behavior.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcASITags.td`
- Purpose: TableGen source for symbolic SPARCv9 ASI tags and lookup tables.
- Important symbols: `ASITag` class, `ASITagsList`, `lookupASITagByName`, `lookupASITagByAltName`, and concrete `ASI_*` definitions.
- Dependencies/integration: generates searchable tables consumed by the asm parser and instruction printer.
- Risks/study notes: only one alternate name is supported per tag, and the visible set here is a subset of all possible ASIs, limited to what this backend models.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcAsmPrinter.cpp`
- Purpose: lowers `MachineInstr` to MC-level assembly output, with SPARC-specific pseudo lowering, PIC/non-PIC GOT materialization, inline-asm operand printing, and 64-bit `.register` directives.
- Important symbols: `SparcAsmPrinter`, `LowerGETPCXAndEmitMCInsts`, `lowerOperand`, `lowerToMCInst`, `emitInstruction`, `emitFunctionBodyStart`, `PrintAsmOperand`, `PrintAsmMemoryOperand`.
- Dependencies/integration: uses `SparcInstPrinter`, `SparcTargetStreamer`, MC specifier expressions, `SparcSubtarget`, and predicate verifier `Sparc_MC::verifyInstructionPredicates`.
- Risks: `GETPCX` lowering is complex and code-model-dependent; PIC path relies on paired temp labels and `%pc22/%pc10` style relocations. Inline asm H/L register-pair printing requires even-numbered high registers and reports errors through `MCContext`.
- Study notes: special handling includes aligning certain atomic ops when `fixTN0011` is enabled, emitting bundle contents explicitly, and marking `%g2/%g3` scratch or `%g6/%g7` ignore in 64-bit functions when used.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcCallingConv.td`
- Purpose: TableGen calling-convention definitions for SPARC 32-bit and 64-bit ABIs, plus callee-saved register sets.
- Important configuration: `CC_Sparc32`, `RetCC_Sparc32`, `CC_Sparc64`, `RetCC_Sparc64`, `CSR`, `RTCSR`. The file also contains detailed ABI commentary for 64-bit parameter-array/register-shadow behavior and frontend/backend responsibilities.
- Dependencies/integration: consumed by generated calling-convention tables used in lowering and return/argument assignment.
- Risks: several FIXME notes remain for `f128` and soft-float handling; 64-bit struct passing depends on IR attributes like `inreg`, `signext`, and frontend coercions being exactly correct.
- Study notes: the prose comments here are unusually valuable; they explain not just the rules, but why the IR is shaped the way the backend expects.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.cpp`
- Purpose: implements prologue/epilogue emission, stack adjustment, frame-index addressing, and leaf-procedure register remapping.
- Important symbols: `emitSPAdjustment`, `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `getFrameIndexReference`, `determineCalleeSaves`, `isLeafProc`, `remapRegsForLeafProc`.
- Dependencies/integration: uses `SparcSubtarget`, `SparcInstrInfo`, `SparcMachineFunctionInfo`, CFI builders, and SPARC ABI constants like stack bias and reserved call-frame space.
- Risks: large SP adjustments assume `%g1` is safely clobberable; leaf-proc optimization rewrites `%i*` to `%o*` and depends on no calls/FP/inline asm/use of `%sp`; stack rounding is target-handled and tightly coupled to ABI-reserved stack areas.
- Study notes: the comments explain the unusual SPARC stack-frame model well. `emitEpilogue` also preserves `%o7` across `TAIL_CALL` via `%g1`, and frame references prefer `%fp` even when a dedicated frame pointer is notionally “disabled”.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.h`
- Purpose: declaration of SPARC frame lowering behavior.
- Important symbols: `SparcFrameLowering`, overrides for prologue/epilogue/call-frame elimination/callee-save determination/frame-index references, plus private leaf-proc and SP-adjustment helpers.
- Dependencies/integration: subclasses `TargetFrameLowering`; used by the target machine/subtarget plumbing.
- Study notes: `targetHandlesStackFrameRounding()` returning true is a key contract with generic PEI logic and matches the custom ABI sizing in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelDAGToDAG.cpp`
- Purpose: SelectionDAG-to-DAG instruction selector for SPARC, including address-mode selection, inline-asm operand repair, and custom division/global-base handling.
- Important symbols: `SparcDAGToDAGISel`, `SelectADDRrr`, `SelectADDRri`, `SelectInlineAsmMemoryOperand`, `tryInlineAsm`, `getGlobalBaseReg`, `Select`.
- Dependencies/integration: uses generated `SparcGenDAGISel.inc`, `SparcSelectionDAGInfo`, `SparcTargetMachine`, `SparcSubtarget`, and SelectionDAG infrastructure.
- Risks: `tryInlineAsm` is intentionally described as a hack copied from ARM and is brittle; it rewrites paired i64 asm operands into `IntPair` registers using glue-sensitive DAG surgery. Custom divide selection manually writes `%y` and only handles non-immediate 32-bit divides in this path.
- Study notes: address selection prefers `reg+imm13`, recognizes `SPISD::Lo` patterns, and rejects direct-call-like target nodes from normal memory-form matching. This file is the main bridge from legalized generic DAG nodes into SPARC-specific machine patterns.
