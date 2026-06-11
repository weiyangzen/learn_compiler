## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.cpp`
- Purpose: target-specific GlobalISel register-bank chooser for AArch64. It decides whether generic virtual registers/instructions should live in GPR, FPR, or CCR banks, and rewrites some MIR when the chosen bank requires type widening/truncation.
- Initialization: `AArch64RegisterBankInfo::AArch64RegisterBankInfo` runs once via `llvm::call_once`, validates TableGen-generated bank data (`AArch64GenRegisterBank.inc` / `.def`), asserts bank coverage/maximum sizes, and checks static `PartialMapping`/`ValueMapping` layout consistency.
- Important symbols: `copyCost` models cross-bank copy cost asymmetrically for `GPR<->FPR` (`FMOV`-style moves). `getInstrAlternativeMappings` exposes multiple legal bankings for `G_OR`, `G_BITCAST`, and 64-bit `G_LOAD`. `getInstrMapping` is the main heuristic engine. `applyMappingImpl` performs custom MIR rewrites for small scalar constants/loads/stores and vector element insertion/dup cases.
- FP/GPR heuristics: `preferGPRForFPImm` prefers integer materialization of some `G_FCONSTANT`s when they are store-only, not representable as `fmov`, but still legal without forcing constant-pool loads. `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, `prefersFPUse`, and `isPHIWithFPConstraints` recursively classify generic ops and a curated intrinsic list to bias mapping toward FPRs.
- Rewriting behavior: small scalar `G_CONSTANT`/`G_LOAD`/`G_STORE` on GPR are widened to 32 bits and truncated back as needed; `foldTruncOfI32Constant` removes `trunc(constant i32)` patterns to help selection; `G_INSERT_VECTOR_ELT` and `AArch64::G_DUP` widen small GPR scalar operands to 32 bits before default mapping.
- Dependencies: heavily coupled to LLVM GISel MIR APIs (`MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `GIntrinsic`) and AArch64 target helpers (`AArch64Subtarget`, `AArch64TargetLowering`, `AArch64_AM::isAdvSIMDModImmType4`).
- Integration role: this file sits between legalization and instruction selection. Its output determines bank copies, legal operand shapes, and whether later selector patterns see FPR-native or GPR-native values.
- Risks/study notes: the logic is heuristic-rich and opcode-specific. Custom mapping IDs must stay synchronized with `getInstrAlternativeMappings`/`applyMappingImpl`. Recursive FP-constraint search is depth-limited (`MaxFPRSearchDepth = 2`), so edge cases can depend on MIR shape. Many comments note costs should eventually come from the scheduling model rather than hardcoded constants.

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.h`
- Purpose: declaration surface for the AArch64 GISel register-bank implementation.
- Important structure: `AArch64GenRegisterBankInfo` extends `RegisterBankInfo` with AArch64-specific static mapping tables and helpers. It defines `PartialMappingIdx` for GPR/FPR sizes and `ValueMappingIdx` for precomputed same-bank, cross-bank-copy, `G_FPEXT`, and special shift mappings.
- Key APIs: `getValueMapping`, `getCopyMapping`, `getFPExtMapping`, and `getRegBankBaseIdxOffset` are the low-level mapping helpers consumed by the `.cpp` logic. `AArch64RegisterBankInfo` overrides `applyMappingImpl`, `copyCost`, `getRegBankFromRegClass`, `getInstrAlternativeMappings`, and `getInstrMapping`.
- FP classification helpers: private methods `isPHIWithFPConstraints`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, `prefersFPUse`, and `isLoadFromFPType` encapsulate the bank-selection heuristics.
- Dependencies: depends on LLVM GISel `GenericMachineInstrs.h`, `RegisterBankInfo.h`, and generated `AArch64GenRegisterBank.inc`.
- Integration role: this header defines the contract consumed by other AArch64 GISel components; the generated bank declarations plus hand-written heuristics are intentionally layered here.
- Risks/study notes: the file documents that this should eventually be more fully TableGen-generated. The enum index values are ABI-like within this implementation because the `.cpp` asserts exact ordering and offsets.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AddressingModes.h`
- Purpose: header-only utility library for AArch64 immediate/addressing encodings used across assembler, disassembler, MC, and codegen layers.
- Important symbols: `ShiftExtendType` plus helpers such as `getShiftExtendName`, `getShifterImm`, `getExtendEncoding`, `getArithExtendImm`, and `getMemExtendImm` encode/decode shift and extend operands for arithmetic and load/store instructions.
- Immediate encoding logic: `processLogicalImmediate`, `isLogicalImmediate`, `encodeLogicalImmediate`, `decodeLogicalImmediate`, and `isValidDecodeLogicalImmediate` implement the AArch64 `N:immr:imms` logical-immediate scheme. These are core bit-manipulation routines with strict structural validation.
- FP immediate helpers: `getFPImmFloat`, `getFP16Imm`, `getFP32Imm`, and `getFP64Imm` convert between IEEE representations and AArch64’s 8-bit floating immediate encoding.
- AdvSIMD/SVE helpers: a large family of `isAdvSIMDModImmType*` / `encode*` / `decode*` functions classify and build NEON modified immediates; SVE helpers such as `isSVECpyImm`, `isSVEAddSubImm`, `isSVEMoveMaskPreferredLogicalImmediate`, `isSVECpyDupImm`, and `isSVELogicalImm` model immediate forms for SVE instructions.
- Dependencies: uses `APInt`, `APFloat`, `bit_cast`, and LLVM bit utilities like `countl_zero`, `countr_zero`, `isShiftedMask_64`.
- Integration role: shared canonical encoding/validation layer. Other files in this work item call into it, for example `preferGPRForFPImm` checks `isAdvSIMDModImmType4`.
- Risks/study notes: this file is dense and correctness-critical. Many functions assume exact bit-width/alignment preconditions and use `assert`/`llvm_unreachable`; mistakes here propagate into instruction encoding, assembler diagnostics, and pattern legality.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AsmBackend.cpp`
- Purpose: MC assembler backend for AArch64. It defines fixup metadata, applies encoded fixups into instruction/data bytes, chooses object writers for Mach-O/ELF/COFF, and implements target-specific NOP emission and Darwin compact unwind generation.
- Fixup handling: `getFixupKindInfo` maps AArch64 fixup enums to bit offsets/sizes. `getFixupKindNumBytes`, `getFixupKindContainereSizeInBytes`, `AdrImmBits`, and `adjustFixupValue` implement the encoding rules, range checks, alignment checks, and COFF/ELF-specific behavior for branches, ADR/ADRP, load/store immediates, and `movw`.
- Relocation policy: `shouldForceRelocation` forces unresolved handling for `ADRP` because page-relative outcome depends on final placement. `applyFixup` calls `maybeAddReloc`, skips literal relocation fixups, handles authenticated 64-bit ELF reloc payloads, patches little- or big-endian bytes, and toggles MOVZ/MOVN selection for signed `movw` immediates.
- Output helpers: `writeNopData` emits zero padding for misaligned prefixes and then canonical A64 NOP words (`0xd503201f`).
- Darwin-specific logic: `DarwinAArch64AsmBackend::generateCompactUnwindEncoding` translates a restricted CFI pattern into compact unwind encodings. It recognizes frameless leaf functions and canonical FP/LR-based frame layouts with ordered X19-X28 and D8-D15 save pairs; otherwise it falls back to DWARF.
- Object-format integration: `createAArch64leAsmBackend` and `createAArch64beAsmBackend` pick `DarwinAArch64AsmBackend`, `COFFAArch64AsmBackend`, or `ELFAArch64AsmBackend` based on `Triple`; ELF big-endian support is explicitly restricted to ELF.
- Dependencies: uses `AArch64FixupKinds.h`, `AArch64MCAsmInfo.h`, `AArch64MCTargetDesc.h`, `Utils/AArch64BaseInfo.h`, Mach-O helpers, and core MC abstractions.
- Risks/study notes: this file is format-sensitive. COFF has several unresolved-fixup masking rules and stricter PC-relative offset constraints. Big-endian handling is special-cased because instructions stay little-endian. Compact unwind acceptance is intentionally narrow and silently falls back to DWARF for unsupported CFI sequences.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFObjectWriter.cpp`
- Purpose: maps AArch64 MC fixups plus `AArch64::Specifier` variants into concrete ELF relocation types, including LP64 vs ILP32 differences and newer authenticated/TLS relocation families.
- Core class: `AArch64ELFObjectWriter` extends `MCELFObjectTargetWriter` and overrides `getRelocType`, `needsRelocateWithSymbol`, and `sortRelocs`. Constructor selects 64-bit vs ILP32 ELF class and always uses RELA-style addends.
- Relocation selection: `getRelocType` first tags TLS symbols as `STT_TLS`, rejects invalid specifier/fixup combinations, then branches on PC-relative vs absolute fixups. It covers ADR/ADRP, branches, `ldr` literal, `add`-imm12, scaled load/store fixups, `movw`, TLS, GOT, GOTTPREL, TLSDESC, authenticated relocations, and memtag/function-init cases.
- ILP32 handling: `R_CLS` chooses `R_AARCH64_P32_*` vs `R_AARCH64_*`. `isNonILP32reloc` rejects relocation forms that have no ILP32 support, especially high-word `movw` fragments and some TLS cases.
- Symbol-vs-section relocation choice: `needsRelocateWithSymbol` forces symbol-based relocations for memtag globals, GOT-based relocations, `.gotpcrel`, and `.plt` references because linker semantics depend on the symbol identity.
- Relocation ordering: `sortRelocs` stable-partitions `R_AARCH64_PATCHINST` to the end so instruction-replacement relocations override operand-only relocations.
- Dependencies: tightly coupled to `AArch64FixupKinds.h`, `AArch64MCAsmInfo.h`, `AArch64MCTargetDesc.h`, ELF constants, and `MCSymbolELF`.
- Integration role: this is the ELF-side companion to `AArch64AsmBackend.cpp`: backend fixups define the encoded field shape, this file defines the relocation record emitted when resolution is deferred.
- Risks/study notes: the error surface is large because legality depends on fixup kind, checked-vs-`NC` variant, TLS model, authentication, and ILP32 mode. Many failure paths intentionally emit `R_AARCH64_NONE` after reporting an error.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFStreamer.cpp`
- Purpose: AArch64-specific ELF streamer that adds ABI mapping symbols (`$x`, `$d`), emits target assembly directives, writes build attributes, and finalizes AArch64 ELF-only section metadata.
- Text streamer: `AArch64TargetAsmStreamer` prints directives such as `.variant_pcs`, `.arch`, `.arch_extension`, AArch64 Windows SEH directives, `.aeabi_attribute`, `.aeabi_subsection`, and `.inst`. It also mirrors attribute emissions into `AArch64TargetStreamer` state for parser/object consistency.
- Object streamer: private `AArch64ELFStreamer` subclasses `MCELFStreamer`. It tracks `LastEMS` per section and overrides `changeSection`, `reset`, `emitInstruction`, `emitBytes`, `emitValueImpl`, and `emitFill` so code regions get `$x` and data regions get `$d`.
- Mapping-symbol policy: with `ImplicitMapSyms`, new sections default to `EMS_A64` for text and `EMS_Data` otherwise. `finish` may inject ending mapping symbols at the end of sections so linker section concatenation starts in the correct state even for “dumb” linkers.
- ELF finalization: `AArch64TargetELFStreamer::finish` emits `.ARM.attributes`, adjusts file-symbol indices after inserting end mapping symbols, propagates `SHF_AARCH64_PURECODE` to an otherwise empty implicit `.text` if any execute-only section exists, and creates `.memtag.globals.static` containing `BFD_RELOC_NONE` relocations for memtagged symbols.
- Variant PCS: `emitDirectiveVariantPCS` marks the symbol’s `st_other` with `ELF::STO_AARCH64_VARIANT_PCS`.
- Dependencies: relies on `AArch64TargetStreamer`, `AArch64BuildAttributes`, ELF section/symbol MC classes, and the target options flag `ImplicitMapSyms`.
- Integration role: bridges textual assembly/object emission with AArch64 ELF ABI requirements that generic `MCELFStreamer` does not know about.
- Risks/study notes: symbol ordering is delicate in `finish`; the code rewrites assembler symbol arrays to keep ending mapping symbols adjacent to their sections and then updates FILE symbol indices. Mapping-symbol behavior depends on `ImplicitMapSyms`, so output can differ materially by option.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFStreamer.h`
- Purpose: minimal declaration header for the AArch64 ELF streamer factory.
- Important symbol: `createAArch64ELFStreamer(const Triple &, MCContext &, std::unique_ptr<MCAsmBackend> &&, std::unique_ptr<MCObjectWriter> &&, std::unique_ptr<MCCodeEmitter> &&)`.
- Dependencies: only includes `llvm/MC/MCELFStreamer.h`; implementation details remain hidden in the `.cpp`.
- Integration role: target registration code can construct the specialized ELF streamer without depending on private implementation classes.
- Risks/study notes: intentionally thin; the real semantics live entirely in `AArch64ELFStreamer.cpp`.

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64FixupKinds.h`
- Purpose: defines the AArch64 target-specific `MCFixupKind` enum used by assembler/backend/object-writer code.
- Important symbols: fixups cover ADR/ADRP 21-bit PC-relative immediates, add-immediate 12-bit fields, scaled load/store 12-bit offsets for sizes 1/2/4/8/16, literal-load 19-bit PC-relative offset, `movw`, and branch/call fixups for 9/14/16/19/26-bit encodings.
- Integration role: this enum is the shared contract across `AArch64AsmBackend.cpp` and `AArch64ELFObjectWriter.cpp`. The backend comment explicitly requires table order to match this declaration.
- Notes on semantics: comments distinguish cases that are instruction-encoding-equivalent but relocation-distinct, such as `fixup_aarch64_pcrel_branch26` vs `fixup_aarch64_pcrel_call26`, and `branch16` being pointer-authentication-only with no relocation generation.
- Risks/study notes: ordering matters because fixup-info tables index by enum ordinal. The `fixup_aarch64_movw` comment is still `FIXME`, which signals the declaration is less descriptive than the implementation paths that use it.
