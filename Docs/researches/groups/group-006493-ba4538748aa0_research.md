## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.cpp`
Purpose: wires up the AVR `TargetMachine`, default CPU/relocation policy, and backend pass pipeline.
Important symbols/configuration: `getCPU()` maps empty/`generic` to `avr2`; `getEffectiveRelocModel()` defaults to `Reloc::Static`; `AVRPassConfig` enables `EnableLoopTermFold`, adds `createAVRShiftExpandPass()`, `createAVRISelDag()`, `createAVRFrameAnalyzerPass()`, `createAVRExpandPseudoPass()`, and `BranchRelaxationPassID`.
Dependencies: `AVRTargetObjectFile`, `AVRMachineFunctionInfo`, `AVRTTIImpl`, pass registry initializers, TableGen-generated selector.
Integration role: central target registration entrypoint via `LLVMInitializeAVRTarget`; constructs singleton `SubTarget`, object-file lowering, and per-function machine info.
Risks: single stored `SubTarget` means no per-function subtarget variation from attributes here; pass ordering is ABI/codegen sensitive, especially pseudo expansion before emit and branch relaxation last.
Study notes: this is the high-level map for AVR codegen flow from IR passes through SelectionDAG to asm emission.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.h`
Purpose: declares AVR’s `CodeGenTargetMachineImpl` subclass and its target-specific overrides.
Important symbols/configuration: `getObjFileLowering()`, `createPassConfig()`, `createMachineFunctionInfo()`, `getTargetTransformInfo()`, `isNoopAddrSpaceCast()`.
Dependencies: `AVRFrameLowering`, `AVRISelLowering`, `AVRInstrInfo`, `AVRSelectionDAGInfo`, `AVRSubtarget`.
Integration role: exposes the backend services other LLVM layers query during codegen.
Risks: `isNoopAddrSpaceCast()` relies only on pointer-size equality; correctness depends on later re-casting before dereference, as noted in comment.
Study notes: the class stores `TLOF` and a single `SubTarget`; useful when tracing where target queries resolve.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetObjectFile.cpp`
Purpose: defines AVR-specific ELF section placement for globals, especially program-memory address spaces.
Important symbols/configuration: initializes `.progmem.data` plus `.progmem1.data` through `.progmem5.data`; `SelectSectionForGlobal()` checks `AVR::isProgramMemoryAddress`, read-only-ness, `hasLPM()`, and `hasELPM()`.
Dependencies: `AVRTargetMachine`, ELF section APIs, address-space helpers from `AVR.h`.
Integration role: bridges IR address spaces to emitted ELF sections that match AVR flash/program-memory access rules.
Risks: unsupported subtarget capabilities only trigger `reportError()` and then fall back; mismatch between address space and CPU feature can surface late during assembly/object emission.
Study notes: key file for understanding how AVR’s multiple program-memory spaces become section names.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetObjectFile.h`
Purpose: declares AVR ELF object-file lowering with cached section handles for program-memory segments.
Important symbols/configuration: `Initialize()`, `SelectSectionForGlobal()`, and six `MCSection*` members for progmem sections.
Dependencies: `TargetLoweringObjectFileELF`.
Integration role: small state holder used by `AVRTargetMachine` and MC emission.
Risks: section pointers are initialized in `Initialize()`, so use before initialization would be invalid.
Study notes: header is minimal; behavior lives almost entirely in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.cpp`
Purpose: customizes loop strength reduction cost comparison for AVR.
Important symbols/configuration: `AVRTTIImpl::isLSRCostLess()` prioritizes instruction count first, then effective register pressure (`NumRegs + extra temp if NumBaseAdds != 0`), then other cost tuple fields.
Dependencies: `TargetTransformInfo::LSRCost`.
Integration role: influences mid-end optimization choices to better fit AVR’s small register file and code-size constraints.
Risks: this is a heuristic; over-prioritizing instruction count may trade away latency or other secondary costs in some cases.
Study notes: compact but important for target-aware optimizer behavior.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.h`
Purpose: declares AVR’s `BasicTTIImplBase` specialization.
Important symbols/configuration: stores `AVRSubtarget *ST` and `AVRTargetLowering *TLI`; constructor binds them from `AVRTargetMachine`.
Dependencies: `AVRSubtarget`, `AVRTargetMachine`, `BasicTTIImpl`.
Integration role: adapter layer exposing AVR-specific answers to generic optimizer queries.
Risks: only `isLSRCostLess()` is overridden here; all other behavior falls back to generic/basic TTI defaults.
Study notes: useful for locating where to add more AVR-specific optimizer hooks.

## `sources/llvm-project/llvm/lib/Target/AVR/AsmParser/AVRAsmParser.cpp`
Purpose: parses AVR assembly into `MCInst`s, including AVR-specific modifiers, odd syntax quirks, and directives.
Important symbols/configuration: `AVRAsmParser`, `AVROperand`, `parseRegister()` with register-pair `rX:rY` handling, case-insensitive register matching, `tryParseRelocExpression()` for `lo8/hi8/hh8/pm/gs`, optional commas, avrtiny register restrictions, literal directive handling for `.long/.word/.short/.byte`.
Dependencies: generated matcher `AVRGenAsmMatcher.inc`, `AVRMCExpr`, `AVRMCELFStreamer`, `MCParser` framework.
Integration role: front door for textual AVR asm and inline asm lowering to MC layer.
Risks: many GCC-compatibility quirks are manual; token/unlex logic around pair registers and relocation modifiers is easy to regress; directive handling contains special symbol-minus-symbol paths via target streamer.
Study notes: most parser behavior beyond TableGen lives here; study `parseOperand`, `parseInstruction`, and `validateTargetOperandClass` first.

## `sources/llvm-project/llvm/lib/Target/AVR/AsmParser/CMakeLists.txt`
Purpose: builds the AVR assembler parser component.
Important symbols/configuration: library `LLVMAVRAsmParser`; links `AVRDesc`, `AVRInfo`, `CodeGenTypes`, `MC`, `MCParser`, `Support`; added to component `AVR`.
Dependencies: MC parser infrastructure and AVR MC/Info libraries.
Integration role: hooks the parser into LLVM’s componentized build.
Risks: link-component drift can break registration or generated matcher availability.
Study notes: confirms the asm parser is a separate library layered on desc/info.

## `sources/llvm-project/llvm/lib/Target/AVR/CMakeLists.txt`
Purpose: top-level AVR backend build definition and TableGen orchestration.
Important symbols/configuration: generates matcher/writer/calling-conv/DAG-isel/disassembler/instr/register/subtarget tables from `AVR.td`; defines `AVRCodeGen`; adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`.
Dependencies: `intrinsics_gen`, core LLVM codegen/MC/analysis libs.
Integration role: the build graph for the entire AVR backend.
Risks: TableGen outputs are foundational; ordering and library membership must stay consistent with source includes and registrations.
Study notes: this file is the backend inventory.

## `sources/llvm-project/llvm/lib/Target/AVR/Disassembler/AVRDisassembler.cpp`
Purpose: decodes AVR instruction bytes into `MCInst`s, including custom load/store and branch/address decoders.
Important symbols/configuration: register decoder tables, `decodeCallTarget`, relative branch decoders, `decodeMemri`, `decodeLoadStore`, `readInstruction16/32`, `getInstruction()` with AVRTiny-first decode path.
Dependencies: generated `AVRGenDisassemblerTables.inc`, MC disassembler APIs, subtarget feature bits.
Integration role: supports `llvm-objdump`/disassembly flows and round-trip MC functionality.
Risks: custom decoders duplicate encoding knowledge from emitter/backend; instruction-size and byte-order handling must match AVR encoding exactly, especially 32-bit instruction word layout.
Study notes: `decodeLoadStore()` is the interesting hand-written piece because AVR LD/ST encodings are irregular.

## `sources/llvm-project/llvm/lib/Target/AVR/Disassembler/CMakeLists.txt`
Purpose: builds the AVR disassembler component.
Important symbols/configuration: library `LLVMAVRDisassembler`; links `AVRInfo`, `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`.
Dependencies: MC disassembler stack.
Integration role: separate plugin-style library registered by target init.
Risks: minimal; mostly build wiring.
Study notes: shows disassembler only depends on target info, not full codegen.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRAsmBackend.cpp`
Purpose: implements AVR fixup adjustment, relocation forcing, fixup metadata, and NOP data emission.
Important symbols/configuration: `adjust::*` helpers for branch/call/immediate/port/LDS-STS fixups; `adjustFixupValue()` central dispatch; `applyFixup()` records relocations when needed and writes bitfields; `getFixupKind()` maps textual reloc names; `getFixupKindInfo()` defines sizes/offsets for every target fixup; `forceRelocation()` always relocates branch/call fixups.
Dependencies: `AVRFixupKinds`, ELF relocation defs, MC assembler/object writer APIs.
Integration role: turns symbolic fixups into either encoded bits or emitted relocations in object files.
Risks: many AVR fixups target non-contiguous bits; comments note workaround by pretending some cover full instruction width. Any enum/table ordering mismatch with `AVRFixupKinds.h` is a hard correctness bug.
Study notes: this is the core ABI/object-format logic for AVR relocations.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRAsmBackend.h`
Purpose: declares the AVR MC asm backend interface.
Important symbols/configuration: `adjustFixupValue`, `applyFixup`, `getFixupKind`, `getFixupKindInfo`, `writeNopData`, `forceRelocation`, `OSType` storage.
Dependencies: `MCAsmBackend`, `AVRFixupKinds`, `Triple`.
Integration role: backend object instantiated from target registration.
Risks: `forceRelocation` is not `const`, unlike many query-style helpers; callers must match declaration/usage.
Study notes: compact summary of MC backend responsibilities.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRELFObjectWriter.cpp`
Purpose: maps AVR fixup kinds and specifier-bearing data fixups to ELF relocation types.
Important symbols/configuration: `AVRELFObjectWriter::getRelocType()` handles generic `FK_Data_{1,2,4}` plus all AVR target fixups; constructor sets `ELF::EM_AVR` and `HasRelocationAddend=true`.
Dependencies: `AVRFixupKinds`, `AVRMCAsmInfo` specifier enums, ELF relocation constants.
Integration role: final translation layer from MC fixup semantics to ELF relocation numbers consumed by linkers.
Risks: exhaustive `switch` with `llvm_unreachable` default means new fixups/specifiers must be added everywhere or object emission breaks.
Study notes: pair this with `AVRAsmBackend.cpp` to understand both fixup encoding and relocation numbering.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRELFStreamer.cpp`
Purpose: sets AVR ELF header flags from subtarget feature bits.
Important symbols/configuration: `getEFlagsForFeatureSet()` maps feature bits to `EF_AVR_ARCH_*`; constructor also sets `EF_AVR_LINKRELAX_PREPARED`.
Dependencies: `AVRMCTargetDesc`, ELF flags, `FeatureBitset`.
Integration role: ensures emitted ELF objects advertise the right AVR architecture and link-relax readiness.
Risks: feature-to-arch mapping is a linear priority chain; overlapping or inconsistent feature sets would silently pick the first matching architecture.
Study notes: important for toolchain interoperability, not instruction semantics.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRELFStreamer.h`
Purpose: declares AVR ELF target streamer wrapper.
Important symbols/configuration: `AVRELFStreamer(MCStreamer&, const MCSubtargetInfo&)`; typed `getStreamer()` cast to `MCELFStreamer`.
Dependencies: `AVRTargetStreamer`, `MCELFStreamer`.
Integration role: object-target streamer used during MC/asm emission to mutate ELF writer state.
Risks: assumes underlying `Streamer` is ELF.
Study notes: very small adapter; logic is in constructor `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRFixupKinds.h`
Purpose: enumerates all AVR-specific fixup kinds and documents their semantic meaning.
Important symbols/configuration: `enum Fixups` from `fixup_32` through `fixup_port5`; `NumTargetFixupKinds`; `fixups::adjustBranchTarget()` right-shifts branch targets by one.
Dependencies: `MCFixup`.
Integration role: shared contract across assembler parser, MC expression handling, code emitter, asm backend, and ELF writer.
Risks: explicit note that order must match `Infos[]` in `AVRAsmBackend.cpp`; mismatch causes silent mis-encoding.
Study notes: this is the canonical fixup taxonomy for AVR.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.cpp`
Purpose: prints `MCInst` back to AVR assembly syntax.
Important symbols/configuration: custom printing for `ld/st` with predec/postinc syntax, `getPrettyRegisterName()` lowering register pairs to low register like GCC, `printOperand`, `printPCRelImm`, `printMemri`.
Dependencies: generated `AVRGenAsmWriter.inc`, `AVRMCTargetDesc`, MC asm info/register info.
Integration role: asm output path for MC/disassembly and inline presentation.
Risks: hand-written `ld/st` formatting must stay aligned with parser/disassembler conventions; incomplete disassembly operands fall back to `<unknown>` in `printPCRelImm`.
Study notes: custom pretty-printing is mostly about GCC-compatible register and memory syntax.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.h`
Purpose: declares the AVR instruction printer.
Important symbols/configuration: overrides `printInst`; helper methods for operand, pcrel, `memri`; static `getPrettyRegisterName`.
Dependencies: `MCInstPrinter`, `AVRMCTargetDesc`.
Integration role: interface consumed by target registration in `AVRMCTargetDesc.cpp`.
Risks: relies on generated declarations for mnemonic and alias printing.
Study notes: header mirrors the custom formatting seams implemented in `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.cpp`
Purpose: defines AVR assembly syntax properties and AVR-specific MC specifier parsing/evaluation.
Important symbols/configuration: `AVRMCAsmInfo` sets ELF asm defaults; `ModifierNames` maps spellings like `lo8`, `pm_hi8`, `gs`; `AVRMCExpr::parseSpecifier()`, `getName()`, `getFixupKind()`, `evaluateAsInt64()`; `printSpecifierExpr()`; `evaluateAsRelocatableImpl()` attaches `S_PM` to relocatable symbols when needed.
Dependencies: `AVRMCExpr`, MC expression/assembler APIs.
Integration role: centralizes textual modifier syntax and constant-folding rules for AVR reloc/modifier expressions.
Risks: modifier support is selective; unsupported specifier states hit `llvm_unreachable`. `evaluateAsInt64()` always returns masked low 8 bits, appropriate for these modifiers but easy to misuse conceptually.
Study notes: key file for understanding how `lo8(symbol)` and `pm(...)` travel through MC.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.h`
Purpose: declares AVR MC asm info and the AVR specifier enum namespace.
Important symbols/configuration: `AVR::Specifier` enum includes `S_HI8/S_LO8/S_HH8/S_HHI8`, `S_PM*`, `S_*_GS`, `S_DIFF*`; overrides `printSpecifierExpr()` and `evaluateAsRelocatableImpl()`.
Dependencies: `AVRMCExpr`, `MCAsmInfoELF`.
Integration role: shared definition point for AVR MC specifier identifiers.
Risks: specifier enum values become part of parser/emitter/object-writer contracts.
Study notes: read this before following modifier-related code paths elsewhere.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.cpp`
Purpose: encodes `MCInst`s to AVR machine code and emits fixups for unresolved operands.
Important symbols/configuration: `addFixup`, `loadStorePostEncoder()` for AVR’s irregular LD/ST bit, `encodeRelCondBrTarget`, `encodeMemri`, `encodeComplement`, `encodeImm`, `encodeCallTarget`, `getExprOpValue`, `getMachineOpValue`, `encodeInstruction()`.
Dependencies: generated `AVRGenMCCodeEmitter.inc`, `AVRMCExpr`, `AVRFixupKinds`, MC fixup/encoding APIs.
Integration role: main MC lowering step from symbolic instructions to bytes-plus-relocations.
Risks: manual post-encoding of load/store is fragile; expression handling intentionally treats pre-wrapped `AVRMCExpr` differently to avoid double-fixup bugs.
Study notes: good companion to disassembler and asm backend when studying exact instruction encodings.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.h`
Purpose: declares AVR machine-code emission helpers.
Important symbols/configuration: private helpers for load/store post-encoding, branch/immediate/call/memri encoding, and expression lowering.
Dependencies: `MCCodeEmitter`, `AVRFixupKinds`.
Integration role: interface registered in `AVRMCTargetDesc.cpp`.
Risks: correctness hinges on helper/template pairing with TableGen-generated encoder calls.
Study notes: header serves as a roadmap to custom encoding cases.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCELFStreamer.cpp`
Purpose: adds AVR-specific emission helper for modifier-tagged values in ELF streams.
Important symbols/configuration: `emitValueForModiferKind()` maps `S_AVR_NONE` to diff reloc kinds by size, or propagates `LO8/HI8/HH8`; emits `MCSymbolRefExpr` with AVR target specifier.
Dependencies: `AVRMCELFStreamer.h`, MC context/object writer APIs.
Integration role: used by asm parser directive handling to emit special relocatable literal values.
Risks: function name typo `Modifer`; supported modifier subset is narrow.
Study notes: this is the bridge between textual directives and relocation-bearing data entries.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCELFStreamer.h`
Purpose: declares AVR-specific `MCELFStreamer` subclass and helper API.
Important symbols/configuration: `SIZE_LONG=4`, `SIZE_WORD=2`, `emitValueForModiferKind()`, constructors initializing `MCII`.
Dependencies: `AVRMCAsmInfo`, `AVRMCTargetDesc`, `MCELFStreamer`.
Integration role: concrete streamer used for AVR ELF output creation.
Risks: stores `MCII` though this file shows no direct use; constructor taking `MCAssembler *` ignores the assembler argument in initializer.
Study notes: mostly infrastructure for the custom helper used by the parser.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.cpp`
Purpose: implements factory creation for AVR target-specific MC expressions.
Important symbols/configuration: `AVRMCExpr::create()`.
Dependencies: `MCContext` allocator placement-new.
Integration role: tiny construction helper used by parser and MC layers.
Risks: none visible; logic lives elsewhere.
Study notes: minimal file.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.h`
Purpose: declares AVR target-specific specifier expressions.
Important symbols/configuration: `AVRMCExpr` extends `MCSpecifierExpr`; stores `Negated`; exposes `create`, `getName`, `getFixupKind`, `evaluateAsConstant`, `parseSpecifier`.
Dependencies: `MCExpr`, `AVRFixupKinds`.
Integration role: carrier type for modifier syntax like `lo8(...)`, `gs(...)`, and negated variants through MC.
Risks: constructor/private state assumes all semantic evaluation is delegated through `AVRMCAsmInfo`.
Study notes: this is the typed node representing AVR relocation/modifier syntax.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.cpp`
Purpose: registers AVR MC-layer services with LLVM’s `TargetRegistry`.
Important symbols/configuration: creators for `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstPrinter`; registration of asm info, code emitter, ELF streamer, target streamers, asm backend in `LLVMInitializeAVRTargetMC()`.
Dependencies: `AVRELFStreamer`, `AVRInstPrinter`, `AVRMCAsmInfo`, `AVRTargetStreamer`, generated MC descs.
Integration role: MC bootstrap for assembler, disassembler, emitter, and streamer components.
Risks: `createMCStreamer()` uses generic `createELFStreamer`, while AVR-specific object target streamer separately sets eflags; split responsibilities can be easy to misread.
Study notes: central registry file for all AVR MC pieces.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.h`
Purpose: declares AVR MC construction entrypoints and imports generated enums/helpers.
Important symbols/configuration: `createAVRMCInstrInfo`, `createAVRMCCodeEmitter`, `createAVRAsmBackend`, `createAVRELFObjectWriter`; generated register/instr/subtarget enums.
Dependencies: MC forward declarations and TableGen outputs.
Integration role: common header shared across target-info/MC/codegen layers.
Risks: generated include order matters.
Study notes: a concise declaration hub for the AVR MC layer.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRTargetStreamer.cpp`
Purpose: implements trivial constructors for AVR target streamers.
Important symbols/configuration: `AVRTargetStreamer`, `AVRTargetAsmStreamer`.
Dependencies: `MCStreamer`, `MCContext`.
Integration role: base infrastructure for object and asm target streamers.
Risks: no behavior here; semantics come from subclasses like `AVRELFStreamer`.
Study notes: effectively boilerplate.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRTargetStreamer.h`
Purpose: declares generic AVR target streamer classes for object and textual output.
Important symbols/configuration: `AVRTargetStreamer : MCTargetStreamer`, `AVRTargetAsmStreamer`.
Dependencies: `MCELFStreamer` transitively.
Integration role: registry-facing types used in MC target description initialization.
Risks: none visible.
Study notes: simple scaffolding layer.

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/CMakeLists.txt`
Purpose: builds the AVR MC description library.
Important symbols/configuration: library `LLVMAVRDesc` includes asm backend/object writer/streamers/inst printer/MC asm info/code emitter/MC expr/target desc; depends on `AVRCommonTableGen`.
Dependencies: `MC`, `AVRInfo`, `Support`, `TargetParser`.
Integration role: package boundary for all AVR MC support.
Risks: generated-table dependency is mandatory; missing it would break many includes.
Study notes: confirms which files belong to MC desc versus full codegen.

## `sources/llvm-project/llvm/lib/Target/AVR/TargetInfo/AVRTargetInfo.cpp`
Purpose: defines the singleton `Target` object and registers AVR target info.
Important symbols/configuration: `getTheAVRTarget()`, `LLVMInitializeAVRTargetInfo()`, triple registration for `llvm::Triple::avr`.
Dependencies: `TargetRegistry`.
Integration role: earliest target-registration layer; other initializers build on this target handle.
Risks: none visible.
Study notes: pure registration file.

## `sources/llvm-project/llvm/lib/Target/AVR/TargetInfo/AVRTargetInfo.h`
Purpose: declares `getTheAVRTarget()`.
Important symbols/configuration: forward declaration of `Target`.
Dependencies: none beyond LLVM target forward type.
Integration role: shared declaration imported by all AVR registration files.
Risks: none.
Study notes: minimal header.

## `sources/llvm-project/llvm/lib/Target/AVR/TargetInfo/CMakeLists.txt`
Purpose: builds the AVR target-info library.
Important symbols/configuration: adds include dirs for generated/parent headers; library `LLVMAVRInfo`; depends on `AVRCommonTableGen`.
Dependencies: `MC`, `Support`.
Integration role: lowest AVR library layer exposing target presence.
Risks: include-directory setup matters for generated headers.
Study notes: separates target-info from MC desc/codegen.

## `sources/llvm-project/llvm/lib/Target/BPF/AsmParser/BPFAsmParser.cpp`
Purpose: parses BPF verifier-style assembly syntax into `MCInst`s.
Important symbols/configuration: `BPFAsmParser`, `BPFOperand`, `PreMatchCheck()` enforcing same-dst constraints on some forms, token/operator parsing with `equalIsAsmAssignment=false`, custom statement-start rules for `*`, register/immediate/operator tokenization, special diagnostics from generated matcher.
Dependencies: generated `BPFGenAsmMatcher.inc`, `BPFMCAsmInfo`, `BPFMCTargetDesc`, `MCParser`.
Integration role: textual assembly frontend for BPF, including unusual non-mnemonic-first syntax.
Risks: parser is highly grammar-specific and token-driven; many operators are split into separate tokens manually (`==`, `!=`, `<<`, etc.), so syntax regressions are easy.
Study notes: key difference from AVR is `HasMnemonicFirst = 0` style parsing.

## `sources/llvm-project/llvm/lib/Target/BPF/AsmParser/CMakeLists.txt`
Purpose: builds the BPF asm parser library.
Important symbols/configuration: `LLVMBPFAsmParser`; links `MC`, `MCParser`, `BPFDesc`, `BPFInfo`, `Support`.
Dependencies: BPF desc/info and MC parser stack.
Integration role: build-time packaging for parser registration.
Risks: minimal.
Study notes: mirrors other target parser CMake patterns.

## `sources/llvm-project/llvm/lib/Target/BPF/BPF.h`
Purpose: top-level BPF backend declarations for passes, selectors, and shared target entrypoints.
Important symbols/configuration: pass factory declarations, `BPF_TRAP` symbol name, new-pass-manager pass classes like `BPFAbstractMemberAccessPass`, `BPFIRPeepholePass`, `BPFASpaceCastSimplifyPass`, `BPFAdjustOptPass`, `BPFPreserveStaticOffsetPass`.
Dependencies: `BPFMCTargetDesc`, LLVM pass infrastructure, `TargetMachine`.
Integration role: common umbrella header for BPF backend components and pass registration.
Risks: mixes legacy and new pass manager APIs; callers need the right pass pipeline context.
Study notes: use this as the index of major BPF target passes.

## `sources/llvm-project/llvm/lib/Target/BPF/BPF.td`
Purpose: TableGen definition of the BPF target, processors, features, asm writer/parser, and instruction-set root.
Important symbols/configuration: subtarget features `ALU32`, `DwarfRIS`, `MisalignedMemAccess`; processors `generic`, `v1`-`v4`, `probe`; `BPFAsmParser` with `HasMnemonicFirst = 0`; parser variant tokenizing characters; `BPF` target tying together instruction set and asm tools.
Dependencies: included TD files for registers, calling convention, instructions, GISel banks.
Integration role: source of generated matchers, encoders, and target metadata across the BPF backend.
Risks: feature names and parser tokenization directly affect frontend syntax and subtarget feature plumbing.
Study notes: essential high-level spec for generated BPF backend artifacts.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFASpaceCastSimplifyPass.cpp`
Purpose: simplifies `addrspacecast -> gep -> addrspacecast` patterns by hoisting the GEP back into the original address space.
Important symbols/configuration: `CastGEPCast::match()`, `changeAddressSpace()`, `rewrite()`, pass `BPFASpaceCastSimplifyPass::run`.
Dependencies: core IR classes, `std::optional`.
Integration role: canonicalizes IR before/around BPF address-space handling to reduce redundant casts.
Risks: only handles a very specific pattern; rewrites types and erases instructions eagerly, so correctness depends on exact address-space symmetry.
Study notes: this is a local peephole that complements later `insertASpaceCasts` logic.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAbstractMemberAccess.cpp`
Purpose: transforms `llvm.preserve.*access.index` and related BPF CO-RE intrinsics into relocatable global loads/GEPs, preserving kernel-structure access semantics across kernels.
Important symbols/configuration: `BPFCoreSharedInfo::insertPassThrough`, `CallInfo`, `AIChain`/`BaseAICalls`, anon-record typedef tracking, `IsPreserveDIAccessIndexCall`, chain validation, `computeBaseAndAccessKey`, `computeAccessKey`, `GetFieldInfo`, `transformGEPChain`, `removePreserveAccessIndexIntrinsic`.
Dependencies: `BPFCORE.h`, `BPFTargetMachine`, DWARF/BTF debug metadata, LLVM intrinsics, debug info types.
Integration role: core CO-RE lowering pass, converting rich debug-typed access chains into relocatable artifacts later consumed by BPF loaders.
Risks: metadata-driven and full of fatal-error paths for malformed or unsupported patterns, especially bitfields, arrays, anonymous typedef cases, and enum/type info requests; global key naming encodes relocation semantics and must stay stable.
Study notes: this is one of the most important BPF target files; the access-key construction and `btf_ama` globals are the critical concepts.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAdjustOpt.cpp`
Purpose: adjusts optimized IR to remain friendlier to the BPF kernel verifier.
Important symbols/configuration: hidden flags `bpf-disable-serialize-icmp` and `bpf-disable-avoid-speculation`; `adjustICmpToBuiltin()` rewrites some compares to `llvm.bpf.compare`; `serializeICMPInBB`/`serializeICMPCrossBB` add passthrough barriers; `avoidSpeculation()` blocks hoisting across control flow; `insertPassThrough()` materializes `llvm.bpf.passthrough`.
Dependencies: `BPFCORE.h`, BPF intrinsics, `PatternMatch`.
Integration role: defensive IR shaping pass before later cleanup restores builtins back to normal IR.
Risks: heuristic and verifier-specific; it intentionally perturbs canonical IR and depends on later cleanup pass to remove passthrough/compare builtins.
Study notes: understand this together with `BPFCheckAndAdjustIR.cpp`, which removes the temporary builtins.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.cpp`
Purpose: lowers BPF machine instructions to assembly/object output and emits BTF/jump-table/cleanup metadata.
Important symbols/configuration: `doInitialization()` creates `BTFDebug` when debug info exists; `doFinalization()` strips unused jump-table globals and weak trap symbol; `emitInstruction()` tracks `BPF_TRAP`, verifies predicates, and lowers via `BPFMCInstLower` or BTF path; `emitFunctionBodyEnd()` emits `.bpf_cleanup` tables; `emitJumpTableInfo()` emits globally visible `BPF.JT.*` objects.
Dependencies: `BTFDebug`, `BPFMCInstLower`, `BPFInstPrinter`, ELF MC APIs, `AsmPrinter`.
Integration role: final BPF backend emission stage for both instructions and target-specific metadata sections.
Risks: cleanup-section semantics reject type-specific catches/filters; finalization mutates module globals; BTF path can alter normal lowering behavior.
Study notes: this is the main late-stage emission file for BPF object output.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.h`
Purpose: declares the BPF asm printer.
Important symbols/configuration: overrides init/finalization, operand printers, `emitInstruction`, `emitFunctionBodyEnd`, `emitJumpTableInfo`; stores `BTF*`, `TargetMachine&`, `SawTrapCall`.
Dependencies: `BPFTargetMachine`, `BTFDebug`, `AsmPrinter`.
Integration role: interface for registration and backend emission.
Risks: `TM` is stored as base `TargetMachine&` and cast back via `getBTM()`.
Study notes: header mirrors the printer’s late-emission responsibilities.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCORE.h`
Purpose: shared constants and helpers for BPF CO-RE relocation support.
Important symbols/configuration: enums for type-id/type-info/enum-value flags; attributes `AmaAttr = "btf_ama"` and `TypeIdAttr = "btf_type_id"`; global `SeqNum`; helpers to insert/remove passthrough and preserve-access calls.
Dependencies: LLVM IR instruction forward declarations.
Integration role: common contract between CO-RE lowering, optimization barriers, and later IR cleanup/checking passes.
Risks: attribute strings and seqnum semantics are effectively part of intra-backend protocol.
Study notes: small but central glue for CO-RE handling.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCallingConv.td`
Purpose: defines BPF calling conventions and callee-saved register sets in TableGen.
Important symbols/configuration: `RetCC_BPF64`, `CC_BPF64`, `RetCC_BPF32`, `CC_BPF32`, `CSR`, `CSR_PreserveAll`; 32-bit ALU mode uses shadow register assignments between `W*` and `R*`.
Dependencies: register definitions from included TD files.
Integration role: feeds generated calling-convention lowering for instruction selection and ABI handling.
Risks: BPF stack argument support is declared but effectively unsupported beyond `CCAssignToStack<8,8>` comments; ALU32 shadow-register behavior is ABI-sensitive.
Study notes: this is the ABI summary for arguments/returns/saved regs.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCheckAndAdjustIR.cpp`
Purpose: validates and post-processes BPF IR before codegen, removing temporary builtins and normalizing memory/address-space patterns.
Important symbols/configuration: `checkIR()` bans relocation globals in PHIs; `removePassThroughBuiltin()`, `removeCompareBuiltin()`, `sinkMinMax()`, `removeGEPBuiltins()`, `insertASpaceCasts()`; `runOnModule()` sequences check then adjust.
Dependencies: `BPFCORE.h`, loop analysis, BPF intrinsics, IR builder/utilities.
Integration role: cleanup pass after earlier verifier/CO-RE-friendly IR transformations, preparing IR for backend lowering.
Risks: several transformations depend on prior passes having inserted specific builtins; `insertASpaceCasts()` clones GEP/cast structure and also rewrites global sections to `.addr_space.N`, which is ABI-visible.
Study notes: this file closes the loop on temporary BPF IR constructs introduced by other passes.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.cpp`
Purpose: provides minimal BPF frame-lowering behavior.
Important symbols/configuration: `hasFPImpl()` always true; empty `emitPrologue`/`emitEpilogue`; `determineCalleeSaves()` clears saves for `R6`-`R9`.
Dependencies: `BPFSubtarget`, machine-frame APIs.
Integration role: reflects BPF’s simple calling convention/frame model in machine codegen.
Risks: intentionally minimal; any future stack/frame complexity must extend this carefully because dynamic stack behavior is largely unsupported elsewhere.
Study notes: notable mostly for what it does not do.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.h`
Purpose: declares the BPF frame-lowering class.
Important symbols/configuration: stack grows down, alignment 8, local area offset 0; `eliminateCallFramePseudoInstr()` erases pseudos.
Dependencies: `TargetFrameLowering`.
Integration role: interface used by BPF subtarget/codegen.
Risks: namespace closing/comment style is sparse; semantics are intentionally bare.
Study notes: ABI assumptions are encoded in constructor parameters.

## `sources/llvm-project/llvm/lib/Target/BPF/BPFIRPeephole.cpp`
Purpose: removes `llvm.stacksave`/`llvm.stackrestore` patterns to avoid unsupported dynamic-stack artifacts when possible.
Important symbols/configuration: `BPFIRPeepholeImpl()` detects single-use `stacksave` plus store and single-use load feeding `stackrestore`, erases them.
Dependencies: LLVM IR/intrinsic classes.
Integration role: late IR cleanup to keep BPF code free of unnecessary stack-pointer manipulations.
Risks: unconditional removal is only safe when eventual stack allocation is constant; comment notes SelectionDAG will still fail if dynamic allocation remains.
Study notes: very targeted peephole with verifier/codegen motivation rather than generic optimization.
