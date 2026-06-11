## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstComments.cpp`
Purpose: implements verbose-asm comment generation for selected X86 `MCInst`s, mainly shuffles/permutations plus higher-level semantic comments for FMA, `vpternlog*`, and `fpclass*`.

Important symbols/configuration:
- Large macro layer (`CASE_*`) compresses opcode-family matching across SSE/AVX/AVX512/masked variants.
- Helpers `getVectorRegSize`, `getRegOperandNumElts`, `getRegName`, `printMasking`.
- Specialized printers: `printFMAComments`, `printPTERNLOGComments`, `printFPCLASSComments`.
- `TernlogFunctions[256]` maps imm8 truth tables to symbolic boolean expressions.
- Top-level `EmitAnyX86InstComments` decodes shuffle masks and prints `dest = src[...]` summaries.

Dependencies:
- `X86ATTInstPrinter::getRegisterName` for register text.
- `X86BaseInfo.h`/`X86MCTargetDesc.h` for opcode/TSFlags/register predicates.
- `X86ShuffleDecode.h` for all mask decoders (`DecodeBLENDMask`, `DecodeUNPCKLMask`, etc.).
- `MCInst`, `MCInstrInfo`, `MCInstrDesc` for operand layout and tied-operand metadata.

Integration role:
- Called by inst printers when `CommentStream` is enabled; purely presentation-side, not encoding/decoding logic.
- Bridges raw opcode families to human-readable algebra or lane-source comments.

Risks:
- Operand indexing is highly manual and varies by reg/mem/mask/broadcast form; easy to break when opcode forms evolve.
- Huge switch coverage is selective and hand-maintained; missing cases silently return `false`.
- `llvm_unreachable("Unknown vector reg!")` assumes only known vector classes reach helpers.

Study notes:
- Read the three specialized comment printers first; they are more semantic than the large shuffle switch.
- For shuffle cases, understand the convention: `ShuffleMask` entries refer to src1/src2 lanes, `SM_SentinelZero`, `SM_SentinelUndef`.
- The final print path canonicalizes equal `Src1Name == Src2Name` to improve span printing.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstComments.h`
Purpose: small public declaration surface for verbose-asm comment emission.

Important symbols/configuration:
- Declares `bool EmitAnyX86InstComments(const MCInst *, raw_ostream &, const MCInstrInfo &);`.

Dependencies:
- Forward declarations only; keeps header light.

Integration role:
- Used by instruction printers to optionally append analysis comments after normal assembly text.

Risks:
- API exposes only boolean success/failure; no finer-grained reason when a comment is unavailable.

Study notes:
- The implementation is intentionally hidden in the `.cpp`; this header only marks the feature boundary.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.cpp`
Purpose: shared assembly-printing utilities for both AT&T and Intel printers.

Important symbols/configuration:
- `printCondCode`, `printSSEAVXCC`, `printVPCOMMnemonic`, `printVPCMPMnemonic`, `printCMPMnemonic` translate immediate predicates into mnemonic suffixes.
- `printCondFlags` formats deferred flag vectors as `{dfv=...}`.
- `printRoundingControl` renders EVEX rounding modifiers.
- `printPCRelImm` handles symbolic vs numeric PC-relative printing.
- `printInstFlags` emits pseudo-prefix annotations like `lock`, `notrack`, `{vex}`, `{evex}`, `{disp8}`, address-size overrides.
- `printVKPair` maps paired mask registers (`K0_K1` etc.) to a printable representative.

Dependencies:
- `X86BaseInfo.h` for opcode classification and TSFlags.
- `MCAsmInfo`, `MCInst`, `MCInstrDesc`, `MCSubtargetInfo`, `Markup`.

Integration role:
- Centralizes suffix/prefix formatting so dialect-specific printers only handle operand syntax and memory formatting.

Risks:
- Many `llvm_unreachable` paths rely on prevalidated immediates/opcodes.
- `printInstFlags` mixes actual prefixes and pseudo-rendering conventions; consumers must understand these are listing annotations, not always explicit source syntax.

Study notes:
- This file is the best place to learn LLVM’s X86 mnemonic-suffix policy for compare families.
- `printPCRelImm` behavior changes under `SymbolizeOperands` and `PrintBranchImmAsAddress`.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.h`
Purpose: abstract shared base for X86 instruction printers.

Important symbols/configuration:
- Inherits `MCInstPrinter`.
- Requires subclass `printOperand`.
- Exposes common helpers for condition-code suffixes, compare mnemonic printing, rounding control, and PC-relative immediates.
- Protected helpers support shared flag/segment/mask-pair printing.

Dependencies:
- Depends on `llvm/MC/MCInstPrinter.h`.

Integration role:
- Base class for `X86ATTInstPrinter` and `X86IntelInstPrinter`, enforcing a shared feature set while leaving operand dialect differences virtual.

Risks:
- Minimal interface, but callers must know which helpers are safe only after opcode validation.

Study notes:
- The separation between public helper methods and protected structural helpers mirrors “mnemonic logic vs dialect plumbing”.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86IntelInstPrinter.cpp`
Purpose: Intel-syntax `MCInst` printer implementation, including custom handling for compare families and verbose comments.

Important symbols/configuration:
- Includes generated writer via `X86GenAsmWriter1.inc`.
- `printInst` emits prefixes, alias/custom compare handling, base instruction, annotation, then optional verbose comments.
- `printVecCompareInstr` rewrites many compare opcodes into mnemonic-suffixed Intel syntax (`vcmp*`, `vpcmp*`, `vpcom*`) when the trailing immediate is in a valid range.
- Operand/memory printers: `printOperand`, `printMemReference`, `printSrcIdx`, `printDstIdx`, `printMemOffset`, `printU8Imm`, `printSTiRegOperand`.

Dependencies:
- `X86InstPrinterCommon` and `X86InstComments`.
- `MCInstrDesc`/`TSFlags` to choose memory width, broadcast notation, mask operand placement, SAE markers.

Integration role:
- User-facing Intel assembly formatter for disassembly/asm emission; also the source of reserved-register spellings reused elsewhere.

Risks:
- `printVecCompareInstr` has large opcode lists and immediate-range checks; new compare forms require manual addition.
- Memory formatting suppresses exact addresses under symbolization, which changes output semantics for tools expecting raw addresses.
- Width selection for broadcast/memory operands depends on dense TSFlags logic.

Study notes:
- Compare-family custom printing is split from autogenerated printing because the immediate becomes part of the mnemonic.
- `printInst` ordering matters: prefixes/aliasing/custom rendering/comments are layered explicitly.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86IntelInstPrinter.h`
Purpose: public declaration of the Intel-syntax printer and its memory-operand convenience wrappers.

Important symbols/configuration:
- Final subclass of `X86InstPrinterCommon`.
- Declares generated hooks: `printAliasInstr`, `printCustomAliasOperand`, `getMnemonic`, `printInstruction`, `getRegisterName`.
- Provides many thin typed-memory wrappers (`printbyte/word/dword/... ptr`, `printSrcIdx*`, `printDstIdx*`, `printMemOffs*`).

Dependencies:
- `X86InstPrinterCommon.h`, `raw_ostream`.

Integration role:
- Header-level interface consumed by MC target registration and by helper code needing stable Intel register names.

Risks:
- Many wrappers are inline and purely syntactic; bugs in base memory printers propagate widely.

Study notes:
- `getRegisterName` is important outside printing too; `populateReservedIdentifiers` uses it to seed Intel keyword collisions.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.cpp`
Purpose: defines target/format-specific assembler metadata for X86 across Darwin, ELF, Microsoft COFF/MASM, and GNU COFF.

Important symbols/configuration:
- CLI flags:
  - `-x86-asm-syntax` selects AT&T vs Intel assembler dialect.
  - `-mark-data-regions` controls jump-table data-region marking.
- `atSpecifiers[]` maps X86 target expression specifiers (`GOTPCREL`, `TLSGD`, `SECREL32`, etc.) to textual suffixes.
- Constructors set pointer size, stack slot size, comment string, exception model, dialect, naming rules, MASM quirks, and Darwin personality-symbol expression behavior.
- `isValidX86UnquotedName` rejects Intel-syntax reserved identifiers.

Dependencies:
- `X86MCAsmInfo.h`, `MCAsmInfo*` base classes, `Triple`, `CommandLine`, `MCSymbolRefExpr`.

Integration role:
- Supplies assembler syntax/ABI metadata to printers, parsers, and object emission.

Risks:
- Dialect-sensitive identifier validation means symbol validity depends on output syntax choice.
- OS/ABI branching is dense; misclassification changes pointer size, exception format, or comment syntax.

Study notes:
- The file is partly policy, partly compatibility workaround; Darwin comments explain historical toolchain constraints.
- `initializeAtSpecifiers` is the binding point between `X86::S_*` enums and textual asm modifiers.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.h`
Purpose: declarations for X86-specific `MCAsmInfo` subclasses and X86 target-expression specifier enums.

Important symbols/configuration:
- Declares `X86MCAsmInfoDarwin`, `X86_64MCAsmInfoDarwin`, `X86ELFMCAsmInfo`, `X86MCAsmInfoMicrosoft`, `X86MCAsmInfoMicrosoftMASM`, `X86MCAsmInfoGNUCOFF`.
- `namespace X86` enum defines specifiers like `S_GOT`, `S_GOTPCREL`, `S_TLSCALL`, `S_TLVP`, `S_COFF_SECREL`.

Dependencies:
- Includes `X86MCExpr.h` plus MC asm-info base headers.

Integration role:
- Shared type/specifier definitions used by asm info, code emitter, and object writers.

Risks:
- Specifier numbering starts at `MCSymbolRefExpr::FirstTargetSpecifier`; stability matters across parser/emitter/object-writer layers.

Study notes:
- This header is the canonical list of X86 target relocation/modifier spellings represented in MC expressions.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCCodeEmitter.cpp`
Purpose: core X86 machine-code encoder, translating `MCInst` plus operands/fixups into bytes.

Important symbols/configuration:
- `X86OpcodePrefixHelper` models REX/REX2/XOP/VEX/EVEX prefix fields and selects the minimal valid prefix kind.
- `X86MCCodeEmitter` methods:
  - `emitPrefixImpl`, `emitVEXOpcodePrefix`, `emitOpcodePrefix`, `emitREXPrefix`
  - `emitImmediate`, `emitRegModRMByte`, `emitSIBByte`, `emitMemModRMByte`
  - `encodeInstruction`
- Utility logic:
  - `isDispOrCDisp8` handles EVEX compressed disp8.
  - `getImmFixupKind`, `startsWithGlobalOffsetTable`, `hasSecRelSymbolRef`, `isPCRel32Branch`.
- Handles rich forms: RIP-relative, 16-bit addressing, SIB, prefix pseudo-flags, fixup specialization for GOT/TLS/SECREL/relaxations.

Dependencies:
- `X86BaseInfo`, `X86FixupKinds`, `X86MCAsmInfo`, `X86MCTargetDesc`, MC infrastructure, ELF relocation constants.

Integration role:
- Central ABI/binary-tooling implementation: every concrete instruction byte stream and relocation/fixup decision flows through here.

Risks:
- Extremely TSFlags-driven; correctness depends on TableGen metadata matching manual form logic.
- Many operand-order cases are encoded manually; subtle form drift can misencode without obvious compile-time failure.
- Fatal errors for illegal high-byte registers under REX/VEX/EVEX are runtime checks.
- Length check enforces 15-byte architectural limit only after full emission.

Study notes:
- The best reading order is: prefix helper, displacement/fixup helpers, `emitMemModRMByte`, then `encodeInstruction`.
- REX2/APX and EVEX handling are already intertwined with legacy paths; this file shows current extensibility pressure.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCExpr.h`
Purpose: X86-specific `MCTargetExpr` representing a register as an expression, mainly for extended variable assignments / inline `.set`-like contexts.

Important symbols/configuration:
- `X86MCExpr` stores `MCRegister Reg`.
- `create`, `getReg`, `printImpl`, `inlineAssignedExpr`, `isEqualTo`.
- `printImpl` emits `%` for AT&T or no prefix for Intel based on `MCAsmInfo::getAssemblerDialect()`.

Dependencies:
- `X86ATTInstPrinter` for register names, MC expression/context/streamer classes.

Integration role:
- Lets the MC layer carry a register-valued target expression with X86-aware printing behavior.

Risks:
- `classof` treats any `MCExpr::Target` as potentially `X86MCExpr`; safe only in X86 contexts.
- `evaluateAsRelocatableImpl` always returns false, so it cannot participate in ordinary relocatable arithmetic.

Study notes:
- This is intentionally tiny: it is more about syntax-preserving expression transport than evaluation.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.cpp`
Purpose: main X86 MC target-registration unit plus shared utility logic for subtargets, asm info creation, register mappings, instruction analysis, and register size conversions.

Important symbols/configuration:
- TableGen includes initialize register/instr/subtarget metadata.
- `X86_MC::ParseX86Triple` derives base feature strings (`+64bit-mode`, `+sse2`, `+x32`, etc.).
- `getDwarfRegFlavour`, `createX86MCSubtargetInfo`, `createX86MCInstrInfo`, `createX86MCRegisterInfo`, `createX86MCAsmInfo`, `createX86MCInstPrinter`, `createX86MCRelocationInfo`.
- `populateReservedIdentifiers` seeds Intel reserved words from `X86IntelInstPrinter::getRegisterName` plus keywords.
- `X86MCInstrAnalysis` implements super-register clearing analysis, PLT discovery, branch evaluation, RIP-relative memory address evaluation, LEA relocation offset extraction.
- `LLVMInitializeX86TargetMC` registers all MC components with `TargetRegistry`.
- `getX86SubSuperRegister` maps between register-size aliases, including high 8-bit regs and R8-R31 families.

Dependencies:
- Nearly every X86 MC component: printers, asm info, target streamers, register/instr/subtarget generated tables, CodeView, Triple/Host support.

Integration role:
- Glue layer for constructing the complete X86 MC backend and exposing shared helper utilities across parsing, printing, encoding, disassembly, and debug-info analysis.

Risks:
- Large static register mapping tables must stay aligned with CodeView and LLVM register enums.
- `getX86SubSuperRegister` is exhaustive and manually expanded; omissions would silently return `NoRegister`.
- Reserved-identifier policy depends on Intel printer spellings staying stable.

Study notes:
- This is the architectural entry point for the subset: target registration, platform selection, and shared analysis all converge here.
- `X86MCInstrAnalysis` is especially relevant for disassemblers and binary tools, not just assembly emission.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.h`
Purpose: public declarations for X86 MC target construction, utility helpers, enums, and generated register/instruction/subtarget interfaces.

Important symbols/configuration:
- Declares builder APIs for code emitter, asm backends, target streamers, ELF/Mach/COFF writers/streamers.
- `namespace X86_MC` utility declarations: memory-operand classification, address-size override test, `emitPrefix`, `createX86MCSubtargetInfo`.
- Defines `DWARFFlavour` and native register-number enum `N86`.
- Declares `getX86SubSuperRegister`.
- Includes generated enum tables for registers, instructions, subtarget features, mnemonic tables.

Dependencies:
- Standard LLVM MC forward declarations plus generated `.inc` files.

Integration role:
- Shared contract header spanning encoding, printing, streamer creation, and target registration.

Risks:
- Public utility surface is wide; consumers can become tightly coupled to MC-internal X86 details like `TSFlags` and memory operand numbering.

Study notes:
- Useful as a map of available X86 MC services before diving into implementations.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MachObjectWriter.cpp`
Purpose: Mach-O relocation writer for X86/X86-64, converting fixups/`MCValue` expressions into Mach relocation entries.

Important symbols/configuration:
- `X86MachObjectWriter` dispatches to `RecordX86Relocation` or `RecordX86_64Relocation`.
- Helpers:
  - `isFixupKindRIPRel`, `getFixupKindLog2Size`
  - `recordScatteredRelocation`
  - `recordTLVPRelocation`
- 64-bit path handles relocation kinds like `X86_64_RELOC_GOT`, `GOT_LOAD`, `TLV`, `BRANCH`, `SIGNED[_1/_2/_4]`, `SUBTRACTOR`.
- 32-bit path handles generic/scattered/TLVP relocations and section ordinals.

Dependencies:
- `X86FixupKinds`, `X86MCAsmInfo`, `X86MCTargetDesc`, Mach-O binary format and object-writer classes.

Integration role:
- Final object-file lowering stage for Mach-O after code emission has produced fixups.

Risks:
- Mach-O relocation rules are format-specific and full of corner cases; many unsupported combinations explicitly error.
- Scattered relocation encodes only 24-bit offsets; oversized sections can fail.
- 64-bit signed RIP-rel workaround logic depends on Darwin linker quirks.

Study notes:
- The comments are valuable: many branches exist solely to match Darwin assembler/linker behavior rather than abstract relocation theory.
- Compare this file with the emitter’s fixup kinds to understand the fixup-to-relocation handoff.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MnemonicTables.cpp`
Purpose: compilation unit that instantiates generated X86 mnemonic lookup tables.

Important symbols/configuration:
- Includes `X86BaseInfo.h`.
- Defines `GET_X86_MNEMONIC_TABLES_CPP` before including `X86GenMnemonicTables.inc`.

Dependencies:
- Entirely driven by generated TableGen output.

Integration role:
- Provides mnemonic-table storage/definitions referenced by declarations in `X86MCTargetDesc.h`.

Risks:
- No local logic; correctness is almost entirely upstream in TableGen generation.

Study notes:
- Treat this as a generated-data anchor, not a behavior file.
