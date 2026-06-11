## `sources/llvm-project/llvm/lib/MC/MCAsmInfo.cpp`
- Purpose: implements `MCAsmInfo` base behavior for assembler syntax policy. Key knobs are CLI overrides `-dwarf-extended-loc` and `-use-leb128-directives`, initialization of `SupportsExtendedDwarfLocDirective` / `HasLEB128Directives`, symbol-name validation, section-directive omission, `AtSpecifier` maps, and relocatable evaluation for `MCSpecifierExpr`.
- Dependencies/integration: uses `MCStreamer`, `MCContext`, `MCExpr`, `MCValue`, and DWARF EH encodings. `getExprForFDESymbol` materializes PC-relative expressions by emitting a temp label through the streamer, so this base class participates directly in unwind/debug expression formation.
- Risks/study notes: `initializeAtSpecifiers` is one-shot and asserts on duplicates; `evaluateAsRelocatableImpl` rejects expressions with `SubSym`; name parsing is intentionally conservative except for target overrides. Good entry point for understanding what target subclasses are expected to customize.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoCOFF.cpp`
- Purpose: defines COFF defaults in `MCAsmInfoCOFF` plus GNU/Microsoft variants. Important settings include `.comm`/`.lcomm` alignment conventions, disabled `.type/.size`, weak/comdat behavior, DWARF support, and COFF-specific capabilities like associative comdats and comdat constants.
- Dependencies/integration: `MCSectionCOFF::shouldOmitSectionDirective`, `setSelection`, and `MCAsmInfoCOFF::printSwitchToSection` turn section metadata (`Characteristics`, COMDAT symbol, uniqueness, selection kind) into concrete `.section` / `.linkonce` syntax.
- Risks/study notes: emission logic is heavily flag-driven and format-sensitive; unsupported COMDAT selection hits `assert(false)`. GNU COFF intentionally disables some comdat reuse, so behavior differs materially across COFF environments.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoDarwin.cpp`
- Purpose: supplies Darwin/Mach-O assembly defaults. Major configuration includes `HasSubsectionsViaSymbols`, Mach-O-specific visibility/weak directives, byte-vs-log2 alignment rules, and relocation/debug settings such as `DwarfUsesRelocationsAcrossSections = false`.
- Dependencies/integration: `isSectionAtomizableBySymbols` inspects `MCSectionMachO` segment/name/type to decide whether symbol boundaries matter for dead stripping/atomization; `useCodeAlign` keys off `S_ATTR_PURE_INSTRUCTIONS`.
- Risks/study notes: atomization rules are format-specific and encoded as hardwired Mach-O section/type checks; changes to literal-pointer or Objective-C-related sections need careful review here.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoELF.cpp`
- Purpose: implements ELF defaults plus full `.section` printer. Important state includes `.note.GNU-stack` creation, `.weak`, private label prefixes, and section switching syntax that maps ELF flags/types/groups/uniqueness to GAS text.
- Dependencies/integration: uses `MCSectionELF`, `Triple`, and `ELF` constants. `printSwitchToSection` is a central formatter for standard syntax, Sun-style Solaris syntax, arch-specific flag letters, merge entry sizes, link-order references, and COMDAT groups.
- Risks/study notes: quoting/escaping is local to `printName`; flag-letter output depends on triple and can diverge by architecture/OS. The section type table includes LLVM-private ELF section kinds, so this file is relevant when adding new ELF section types.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoGOFF.cpp`
- Purpose: provides GOFF/zOS assembly properties and section-switch emission. Base config sets GOFF directives/prefixes; helpers `emitCATTR` and `emitXATTR` serialize GOFF attribute records for section/element/part definitions.
- Dependencies/integration: tightly coupled to `MCSectionGOFF`, `MCSymbolGOFF`, and `GOFF::*` enums. `printSwitchToSection` recursively ensures parent sections are emitted before element/part references and emits aliases when external names exist.
- Risks/study notes: section emission mutates `Sec.Emitted` via `const_cast`, so ordering/statefulness matters. Unsupported `SymbolType` is fatal via `llvm_unreachable`, and attribute correctness depends on the parent/ADA relationships already being populated.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoWasm.cpp`
- Purpose: sets Wasm asm defaults and prints Wasm `.section` directives. Key config mirrors ELF in some places (`.weak`, `.L` prefixes) but section flags are Wasm-specific: passive, comdat-group, strings, TLS, retain.
- Dependencies/integration: consumes `MCSectionWasm`, `MCSymbolWasm`, and `wasm` segment flags. `printSwitchToSection` emits group/comdat and uniqueness metadata and reuses the same local `printName` quoting logic pattern as ELF.
- Risks/study notes: section type emission is explicitly TODO, so text assembly round-tripping may not preserve all section semantics. This file is mainly about textual syntax, not binary encoding.

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoXCOFF.cpp`
- Purpose: configures AIX/XCOFF assembly rules and section switching. Important settings include disabled ASCII directives, forced `.vbyte` for 16/32-bit data, quoted-name restrictions, LEB128 override behavior, AIX exception model, and XCOFF-specific symbol character policy.
- Dependencies/integration: `printSwitchToSection` dispatches on `MCSectionXCOFF` kind, mapping class, csect type, and DWARF subtype flags, with helpers like `printCsectDirective`; uses `report_fatal_error` for unsupported kind/class combinations.
- Risks/study notes: logic is branchy and encodes many XCOFF invariants directly; wrong `SectionKind`/mapping-class pair is treated as fatal. The AIX-specific name acceptance override is important because it feeds both parsing and rename behavior elsewhere.

## `sources/llvm-project/llvm/lib/MC/MCAsmMacro.cpp`
- Purpose: debug-only dumping support for macro definitions and parameters. `MCAsmMacroParameter::dump` prints parameter metadata (`:req`, `:vararg`, default token list), and `MCAsmMacro::dump` prints parameters, locals, and raw body.
- Dependencies/integration: depends only on `AsmToken` stringification and `raw_ostream`; guarded by `!NDEBUG || LLVM_ENABLE_DUMP`, so it exists for diagnostics/introspection rather than production emission.
- Risks/study notes: no parsing or expansion logic appears here; this file is only useful when tracing macro state during debugging.

## `sources/llvm-project/llvm/lib/MC/MCAsmStreamer.cpp`
- Purpose: the text-assembly backend (`MCAsmStreamer`) that turns `MCStreamer` events into `.s` output. It owns formatter state, verbose comments, optional assembler backend/emitter for encoding comments, and implements a very large surface of directives: section switches, symbol attrs, data emission, DWARF/CodeView/CFI/WinEH, XCOFF/COFF/Mach-O specifics, raw text, and final debug-line handling.
- Dependencies/integration: central nexus between `MCContext`, `MCAsmInfo`, `MCAssembler`, `MCInstPrinter`, `MCCodeEmitter`, target streamers, and object-format-specific section/symbol classes. It both mirrors semantic state into text and forwards many operations to `MCStreamer` to keep internal bookkeeping consistent.
- Risks/study notes: behavior is highly target-conditional (`MAI->isAIX()`, object format, comment syntax, target streamer presence). Important subtle areas are fallback value emission for unsupported sizes, AIX-special DWARF handling, explicit vs verbose comments, fixup/encoding comments, and section-switch visibility. This is the key file for understanding textual assembly emission end to end.

## `sources/llvm-project/llvm/lib/MC/MCAssembler.cpp`
- Purpose: assembler-layout and fixup engine for object emission. It owns section/symbol registration, symbol-offset evaluation, fragment sizing/writing, iterative layout/relaxation, `.reloc` grouping, fixup evaluation/application, and final object-writer handoff.
- Dependencies/integration: coordinates `MCAsmBackend`, `MCCodeEmitter`, `MCObjectWriter`, `MCExpr`/`MCValue`, and all `MCFragment` kinds. `layout`, `relaxOnce`, and `writeSectionData` are the core pipeline from abstract fragments to fully fixed-up bytes.
- Risks/study notes: many correctness-sensitive paths are here: PC-relative evaluation with `Stretch`, relaxation convergence, BSS validation, fallback absolute-symbol evaluation, and fragment-kind-specific sizing/writing. Several comments note truncation and target quirks; this is the main place to study relocation resolution and fragment relaxation semantics.

## `sources/llvm-project/llvm/lib/MC/MCCodeEmitter.cpp`
- Purpose: minimal base implementation for instruction encoders. It provides default constructor/destructor and two fatal diagnostic helpers: `reportUnsupportedInst` and `reportUnsupportedOperand`.
- Dependencies/integration: relies on `MCInst` stream printing and `reportFatalInternalError`; intended for target-specific subclasses to call when their encoding tables/helpers cannot handle an instruction or operand.
- Risks/study notes: no encoding logic exists here; failures are hard fatal errors, so target emitters need to guard unsupported cases carefully before reaching these helpers.

## `sources/llvm-project/llvm/lib/MC/MCCodeView.cpp`
- Purpose: stores and emits CodeView debug state from `.cv_*` directives. It manages file table/string table state, function and inline-callsite metadata, line-entry collection, and deferred encoding for inline-line tables and def-range records.
- Dependencies/integration: interacts with `MCObjectStreamer`, `MCAssembler`, `MCContext`, CodeView constants/record layouts, and specialized fragments (`MCCVInlineLineTableFragment`, `MCCVDefRangeFragment`). Much of the output is deferred until assembler layout can compute label differences and section-relative fixups.
- Risks/study notes: correctness depends on stable file/function registration order and same-section assumptions for line labels. Compression logic (`compressAnnotation`) and def-range splitting at `MaxDefRange` are format-specific and easy places for off-by-one or oversized-record bugs.

## `sources/llvm-project/llvm/lib/MC/MCContext.cpp`
- Purpose: global MC allocation/state hub. It owns target environment selection, allocators, symbol/section uniquing, temp/local symbol creation, DWARF/CodeView context state, path remapping, inline source manager, and diagnostic routing.
- Dependencies/integration: almost every MC subsystem depends on `MCContext` for object-format-specific symbol/section factories (`getELFSection`, `getCOFFSection`, `getWasmSection`, `getXCOFFSection`, etc.), symbol parsing/renaming, and debug bookkeeping. It bridges `MCAsmInfo` policy into concrete symbol/section creation.
- Risks/study notes: many invariants live here: XCOFF renaming for invalid symbol names, COFF COMDAT redefinition checks, ELF section uniquing keys, temp-label naming mode, and reset-time allocator destruction. This is the best file to study ownership/lifetime and object-format dispatch in the MC layer.

## `sources/llvm-project/llvm/lib/MC/MCDXContainerStreamer.cpp`
- Purpose: tiny factory wrapper that constructs `MCDXContainerStreamer` with backend/object-writer/code-emitter ownership.
- Dependencies/integration: ties `MCContext`, `MCAsmBackend`, `MCObjectWriter`, and `MCCodeEmitter` into the DXContainer streamer creation path exposed through `TargetRegistry`.
- Risks/study notes: no logic beyond construction; the interesting DXContainer behavior is in the writer and streamer class definitions elsewhere.

## `sources/llvm-project/llvm/lib/MC/MCDXContainerWriter.cpp`
- Purpose: writes DXContainer binaries from assembled sections. It computes part offsets/sizes, emits the DXBC header, per-part headers, optional DXIL program header, section payloads, and 4-byte padding.
- Dependencies/integration: consumes `MCAssembler` section sizes/data and `MCContext` target triple info to derive shader kind, OS-version-based program version, and DXIL version fields. Section names are treated as 4-byte part identifiers.
- Risks/study notes: multiple 32-bit size assertions guard format limits; DXIL is special-cased twice (offset computation and header emission). The function currently returns `0` despite writing output, so callers likely ignore the return value or interpret it differently than other object writers.

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/CMakeLists.txt`
- Purpose: build manifest for the `LLVMMCDisassembler` component library.
- Dependencies/integration: compiles five source files and links against `MC`, `Support`, and `TargetParser`, establishing that the disassembler public interface depends on core MC infrastructure plus triple parsing.
- Risks/study notes: no conditional logic is visible here; changes in library boundaries or new source files must be reflected manually.

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/Disassembler.cpp`
- Purpose: implements the public C disassembler API (`LLVMCreateDisasm*`, `LLVMDisasmInstruction`, `LLVMSetDisasmOptions`, `LLVMDisasmDispose`). It builds the full MC disassembly stack from a triple/CPU/features and prints one decoded instruction at a time.
- Dependencies/integration: wires together `TargetRegistry`, `MCRegisterInfo`, `MCAsmInfo`, `MCInstrInfo`, `MCSubtargetInfo`, `MCContext`, `MCDisassembler`, `MCRelocationInfo`, `MCSymbolizer`, and `MCInstPrinter`. Option handlers mutate printer/context behavior for markup, hex immediates, comments, alt syntax, latency, and color.
- Risks/study notes: `SoftFail` is treated the same as `Fail` and returns 0 bytes; callers must decide fallback stepping. Comment emission assumes newline-terminated entries, and asm-printer variant switching simply toggles between dialect `0` and `1`, so targets with more complex variant models are not represented here.
