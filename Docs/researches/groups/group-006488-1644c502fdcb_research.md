## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.cpp`
- Purpose: core ARM `MCAsmBackend` implementation for fixup classification, relaxation, fixup encoding, NOP emission, Darwin compact-unwind synthesis, and target-format backend creation.
- Important symbols: `ARMAsmBackend::getFixupKindInfo` defines LE/BE metadata tables for every ARM target fixup; `adjustFixupValue` is the main ABI-sensitive encoder for branches, movw/movt, Thumb immediates, PC-relative loads, Branch Future/MVE loop fixups, and TLS-call exceptions; `applyFixup` masks encoded bits into fragment bytes after optional relocation emission.
- Relaxation logic: `getRelaxedOpcode`, `mayNeedRelaxation`, `reasonForFixupRelaxation`, `fixupNeedsRelaxationAdvanced`, and `relaxInstruction` collectively widen Thumb instructions (`tBcc`, `tLDRpci`, `tADR`, `tB`) or turn `tCBZ/tCBNZ` into `tHINT` when ranges or interworking constraints demand it.
- Dependencies/integration: heavily coupled to `ARMFixupKinds.h`, `ARMAddressingModes.h`, `ARMMCTargetDesc.h`, `MCAssembler`/`MCContext`/`MCSubtargetInfo`, ELF/Mach-O symbol typing, and backend subclasses (`Darwin`, `ELF`, `WinCOFF`); `needsInterworking` and `shouldForceRelocation` connect assembler-time encoding to linker-visible ARM/Thumb state.
- ABI/object-format behavior: Mach-O may inject the Thumb bit into MOVW/MOVT and `.word` addends for external Thumb functions; COFF rejects unresolved Thumb branch relocations with nonzero symbol offsets for certain relocation kinds; ELF keeps some MOVW/MOVT high-half adjustments unresolved so the linker can finish them.
- Risks/study notes: this file embeds many off-by-4/off-by-8 and halfword-swapping rules, so endianness and Thumb-vs-ARM PC semantics are easy regression points; `getFixupKindInfo` ordering must stay identical to `ARMFixupKinds.h`; `evaluateFixup`’s pre-seeding for Thumb alignment is subtle and specifically guards relaxation/stretch epoch mismatches.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.h`
- Purpose: declares the shared ARM assembler backend API used by format-specific subclasses.
- Important symbols: `hasNOP` gates true architectural NOP encodings on `ARM::HasV6T2Ops`; public methods expose fixup lookup/info, relocation forcing, fixup evaluation/application, instruction relaxation, relaxation diagnostics, NOP writing, and pointer size (`4` bytes).
- Dependencies: inherits `MCAsmBackend`; depends on ARM target enums from `ARMFixupKinds.h` and `ARMMCTargetDesc.h`, plus `MCSubtargetInfo`.
- Integration role: base class for Darwin/ELF/WinCOFF backends; centralizes format-independent ARM/Thumb encoding policy while subclasses mainly supply object writers and optional relocation-name lookup overrides.
- Risks/study notes: constructor ignores `Target &T` and only forwards endianness to `MCAsmBackend`; `shouldForceRelocation` is non-`const`, so callers must use the concrete backend instance rather than generic const access patterns.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendDarwin.h`
- Purpose: Darwin-specific ARM backend wrapper around `ARMAsmBackend`.
- Important symbols: stores `MCRegisterInfo &MRI`, `Triple TT`, and `Subtype`; `createObjectTargetWriter` selects Mach-O ARM object writer; `generateCompactUnwindEncoding` is overridden for Darwin compact unwind generation.
- Dependencies: `MachO::getCPUType/getCPUSubType`, `MCObjectWriter`, `MCContext`, and the generic ARM backend.
- Integration role: binds assembler backend behavior to Mach-O output and compact-unwind metadata generation; always uses little-endian ARM.
- Risks/study notes: subtype is derived with `cantFail`, so invalid triples would be fatal; the compact-unwind implementation in the `.cpp` only emits nonzero encodings for armv7k and otherwise falls back to DWARF-or-none behavior.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendELF.h`
- Purpose: ELF-specific ARM assembler backend specialization.
- Important symbols: `OSABI` field is preserved for object-writer construction; overrides `createObjectTargetWriter` and `getFixupKind`.
- Dependencies: generic `ARMAsmBackend`, ELF object writer factory from `ARMMCTargetDesc.h`, and `MCObjectWriter`.
- Integration role: extends base backend with ELF relocation-name parsing from textual `.reloc`/relocation aliases and constructs the correct ELF target writer for ARM.
- Risks/study notes: `OSABI` directly affects emitted ELF header ABI tags, including FDPIC mode; fixup-name lookup is intentionally ELF-only, with the base implementation returning `nullopt`.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendWinCOFF.h`
- Purpose: Windows COFF-specific ARM backend specialization.
- Important symbols: only custom behavior is `createObjectTargetWriter`, which returns `createARMWinCOFFObjectWriter()`.
- Dependencies: inherits `ARMAsmBackend`; uses COFF object-writer factory from target descriptors.
- Integration role: minimal adapter that reuses common ARM fixup/relaxation logic while selecting WinCOFF emission; hardwired little-endian.
- Risks/study notes: most COFF-specific semantic restrictions actually live in `ARMAsmBackend.cpp` fixup handling, not here, so this header is thin but still required for factory dispatch.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMBaseInfo.h`
- Purpose: shared ARM MC-layer constants/helpers for operand decoding, addressing modes, barrier options, instruction flags, and target operand flags.
- Important symbols: `ARM_PROC`, `ARM_MB`, `ARM_TSB`, and `ARM_ISB` stringify instruction-encoded option fields; `isARMLowRegister` tests `r0-r7`; `ARMII::AddrMode`, `IndexMode`, `TOF`, and the large instruction-flag enum define encoding metadata used across assembler, printer, and codegen tables.
- Dependencies: includes generated/descriptor-level `ARMMCTargetDesc.h`, `Utils/ARMBaseInfo.h`, and `llvm_unreachable`.
- Integration role: provides stable enums and bit layouts shared by TableGen-generated instruction descriptions and MC consumers; many printer/backend helpers depend on these exact encodings.
- Risks/study notes: several enums directly encode ABI or instruction-bit meanings, so renumbering is dangerous; the flag namespace mixes operand flags, form bits, domain bits, and bitfield shifts in one header, so readers need to separate semantic layers carefully.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFObjectWriter.cpp`
- Purpose: maps ARM ELF fixups/specifiers to concrete ELF relocation types and decides when relocations must stay symbol-based instead of section-relative.
- Important symbols: `ARMELFObjectWriter::getRelocType` is the main relocation selector for data, branches, movw/movt, Thumb ALU fragments, TLS, GOT, FDPIC, and PREL31 forms; `needsRelocateWithSymbol` preserves Thumb-bit semantics and conservatively keeps most relocations symbol-relative.
- Dependencies: `ARMFixupKinds.h`, `ARMMCAsmInfo.h` specifier enums, `MCValue`, `MCSymbolELF`, `object::getELFRelocationTypeName`, and `MCELFObjectTargetWriter`.
- Integration role: consumes fixup kinds/specifiers produced by parser/backend code and converts them into ARM ELF ABI relocations consumed by linkers.
- ABI-specific behavior: TLS-related specifiers mark the target symbol as `STT_TLS`; FDPIC-only relocations are accepted only when `OSABI == ELFOSABI_ARM_FDPIC`, otherwise a diagnostic is emitted.
- Risks/study notes: relocation selection depends on both `IsPCRel` and ARM-specific `Target.getSpecifier()`, not just fixup kind; the symbol-vs-section decision is intentionally conservative, so changing it can break Thumb interworking or linker expectations.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFStreamer.cpp`
- Purpose: ARM-specific ELF streamer/target streamer implementation for textual directives, ELF mapping symbols (`$a/$t/$d`), `.ARM.attributes`, and EHABI unwind section emission.
- Important symbols: `ARMTargetAsmStreamer` prints ARM directives in assembly form; `ARMTargetELFStreamer` records high-level attributes and forwards EH/unwind actions; `ARMELFStreamer` extends `MCELFStreamer` to inject mapping symbols, emit raw instructions/data with ARM/Thumb state, and build `.ARM.exidx`/`.ARM.extab` entries.
- Dependencies: `ARMMCTargetDesc.h`, `ARMUnwindOpAsm.h`, `ARMMCAsmInfo.h`, `Utils/ARMBaseInfo.h`, ARM build-attributes/EHABI support, `MCELFStreamer`, `MCSectionELF`, and `MCSymbolELF`.
- Integration role: this is where parser/emitter state becomes ARM ELF object-file conventions: section attributes, Thumb-function marking, TLS descriptor annotations, execute-only `.text` handling, and exception metadata all converge here.
- EHABI path: `emitFnStart/emitFnEnd`, `emitSetFP`, `emitMovSP`, `emitPad`, `emitRegSave`, and `emitUnwindRaw` accumulate unwind state and serialize compact opcodes either inline in `.ARM.exidx` for personality 0 or via `.ARM.extab`; Android suppresses the GC-protecting `R_ARM_NONE` personality relocation.
- Mapping-symbol behavior: data/code boundaries are inferred from emission APIs rather than explicit directives; `LastEMSInfo` tracks per-section state and delays `$d` creation until data is confirmed, avoiding redundant symbols.
- Risks/study notes: this file is stateful and order-sensitive; missing `FlushPendingOffset`/`FlushUnwindOpcodes` calls would corrupt unwind streams, and any new emission path must preserve `$a/$t/$d` transitions or disassemblers/debuggers may misclassify bytes.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMFixupKinds.h`
- Purpose: canonical enumeration of ARM target fixup kinds used by the assembler backend, object writers, and printers.
- Important symbols: fixups cover ARM/Thumb PC-relative loads, ADR, branches, BL/BLX, MOVW/MOVT, Thumb split-byte relocations, mod-imm/T2 immediates, and MVE/Branch-Future loop constructs (`fixup_bf_*`, `fixup_wls`, `fixup_le`).
- Dependencies: built on `MCFixup`’s `FirstTargetFixupKind`/`LastTargetFixupKind`.
- Integration role: ordering is ABI-critical because `ARMAsmBackend.cpp`’s `MCFixupKindInfo` tables assume exact enum order; relocation writers also pattern-match these values.
- Risks/study notes: comments distinguish similar-looking fixups by scaling, encoded-bit omissions, and Thumb halfword reordering; those distinctions drive the very different encoders in `adjustFixupValue`, so treating them as interchangeable would be incorrect.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMInstPrinter.cpp`
- Purpose: renders ARM/Thumb `MCInst` objects into assembly syntax, including aliases, canonical mnemonics, addressing modes, predicate suffixes, special register names, vector lists, and immediates.
- Important symbols: `printInst` handles many manual special cases before falling back to TableGen-generated `printInstruction`/`printAliasInstr`; helpers such as `printOperand`, `printAddrMode*`, `printModImmOperand`, `printMSRMaskOperand`, and vector-list printers encode ARM syntax details.
- Dependencies: `ARMAddressingModes.h`, `ARMBaseInfo.h`, generated `ARMGenAsmWriter.inc`, `MCInstPrinter`, `MCInstrInfo`, `MCRegisterInfo`, and system-register lookup utilities from `Utils/ARMBaseInfo.h`.
- Integration role: turns encoded/decoded MC operands back into user-facing GNU-style ARM syntax; also supports address-style branch printing and verbose comments through base `MCInstPrinter` features.
- Notable behavior: canonicalizes some instructions into preferred aliases (`push/pop/vpush/vpop`, `TSB`, special `t2DSB` cases, MOV-shift forms); merges decoded register pairs for `LDREXD`/`STREXD`-family instructions to match table definitions; prints Thumb literals and ADR offsets with ARM-specific signed formatting conventions.
- Risks/study notes: many helpers assume exact operand layouts from TableGen instruction defs; several paths treat `INT32_MIN` specially to preserve `#-0` formatting, which is easy to miss in refactors; register-list printing asserts sorted operands for most instructions.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMInstPrinter.h`
- Purpose: declares the ARM instruction printer interface and all operand-formatting helpers used by generated asm-writer code.
- Important symbols: exposes `printInst`, `printRegName`, alias support, dozens of addressing/immediate/vector/predicate helpers, templated ADR/address-mode helpers, and MVE-specific printers; `DefaultAltIdx` selects register naming style.
- Dependencies: `ARMMCTargetDesc.h` for register enums and `MCInstPrinter` for the base interface.
- Integration role: companion declaration for `ARMInstPrinter.cpp`; generated `ARMGenAsmWriter.inc` relies on this helper surface to print operand classes emitted by TableGen.
- Risks/study notes: public helper count is high because TableGen-generated printers call them directly; signature stability matters, especially for overloaded helpers that accept optional `Address` arguments for branch/literal formatting.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.cpp`
- Purpose: defines target-specific `MCAsmInfo` variants for Darwin, ELF, Microsoft COFF, and GNU COFF, plus ARM specifier-expression printing/constructors.
- Important symbols: `atSpecifiers[]` maps ARM/COFF target specifiers to textual suffixes; each `*MCAsmInfo` constructor sets comment syntax, alignment semantics, exception model, debug support, endianness, and max instruction length; `ARM::printSpecifierExpr` prints `:upper16:`, `:lower16:`, and Thumb byte-slice forms.
- Dependencies: `ARMMCAsmInfo.h`, `MCExpr`, `Triple`, and `raw_ostream`.
- Integration role: establishes assembler syntax/ABI defaults per object format, including whether specifiers print as `foo(plt)` or `foo@PLT`, whether external assemblers need DWARF register numbers, and what exception-handling flavor to advertise.
- Notable configuration: ELF/Darwin/COFF all use `@` as comment prefix here; `MaxInstLength = 6` accounts for implicit-IT conditional Thumb instructions; ELF defaults to ARM EHABI except on NetBSD, while Darwin chooses SjLj except watch ABI.
- Risks/study notes: `setUseIntegratedAssembler(false)` for ELF changes CFI register rendering due to external `gas` limitations; specifier printing deliberately refuses relocatable evaluation in the corresponding headers, so these expressions are intended to survive to relocation handling.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.h`
- Purpose: declares ARM-specific `MCAsmInfo` subclasses and the ARM target-specifier namespace used in expressions and relocations.
- Important symbols: `ARMMCAsmInfoDarwin`, `ARMELFMCAsmInfo`, `ARMCOFFMCAsmInfoMicrosoft`, and `ARMCOFFMCAsmInfoGNU` all override `printSpecifierExpr` and disable relocatable evaluation of ARM specifier expressions; `ARM::Specifier` enum defines `S_HI16`, `S_LO16`, TLS/GOT/PLT/FDPIC specifiers, and COFF/section-relative forms.
- Dependencies: `MCAsmInfoCOFF/Darwin/ELF`, `MCExpr`, `MCAssembler`, and `MCValue`.
- Integration role: this header is the shared contract between parser/specifier-expression creation, asm-info printing, backend fixup handling, and ELF/COFF relocation writers.
- Risks/study notes: the enum starts at `MCSymbolRefExpr::FirstTargetSpecifier`, so numbering must remain coordinated with generic MC infrastructure; `evaluateAsRelocatableImpl` always returning `false` means target specifier expressions are intentionally preserved rather than folded during generic MC evaluation.
