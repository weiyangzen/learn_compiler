## `sources/llvm-project/llvm/lib/MC/MCParser/DarwinAsmParser.cpp`
- Purpose: Mach-O/Darwin-specific `MCAsmParserExtension` that registers and implements Darwin assembler directives, especially section-switching, symbol metadata, zero-fill/TLS directives, data-region markers, and OS/build version directives.
- Important symbols/configuration: `DarwinAsmParser`, `addDirectiveHandler`, `parseSectionSwitch`, `LastVersionDirective`, many `parseSectionDirective*` helpers mapping legacy Darwin directives to fixed Mach-O segment/section/type/align/stub-size tuples, plus `parseVersionMin`/`parseBuildVersion` for deployment target metadata.
- Dependencies: tightly coupled to `MCAsmParser`, `AsmLexer`, `MCStreamer`, `MCContext`, `MCSectionMachO`, `MCSymbol`, Mach-O constants from `llvm/BinaryFormat/MachO.h`, and `Triple` for target OS checks.
- Integration role: converts textual Darwin directives into streamer actions such as `switchSection`, `emitSymbolAttribute`, `emitZerofill`, `emitTBSSSymbol`, `emitVersionMin`, `emitBuildVersion`, `emitLinkerOptions`, and `emitDataRegion`; this is the parser-side bridge from assembly syntax to Mach-O object semantics.
- Risks/edge cases: many directives are syntax-sensitive and reject trailing tokens; some behavior is explicitly approximate or incomplete (`.dump`, `.load`, `.lsym`, section alignment FIXME comments, arch-specific FIXME comments, hacky `Segment == "__TEXT"` text detection); `.secure_log_unique` depends on `AS_SECURE_LOG_FILE` and mutates external state; version directives warn on target/OS mismatch and silently allow later override.
- Study notes: good file to trace how legacy assembler spellings are normalized into `MCStreamer` APIs; useful hotspots are `.section` parsing via `MCSectionMachO::ParseSectionSpecifier`, deprecation warnings for coal sections, and the separation between syntactic validation here versus final object emission in streamer/context layers.

## `sources/llvm-project/llvm/lib/MC/MCParser/ELFAsmParser.cpp`
- Purpose: ELF-specific parser extension implementing common ELF assembler directives for sections, symbol visibility/type/versioning, subsection selection, and ELF note/profile metadata.
- Important symbols/configuration: `ELFAsmParser`, `parseSectionSwitch`, `parseSectionArguments`, `parseSectionName`, `parseSectionFlags`, `parseSunStyleSectionFlags`, `maybeParseSectionType`, `parseGroup`, `parseLinkedToSym`, and directive handlers for `.section`, `.pushsection`, `.popsection`, `.size`, `.type`, `.symver`, `.version`, `.weakref`, `.subsection`, and visibility directives.
- Dependencies: uses `MCAsmParser`, `MCAsmParserExtension`, `AsmLexer`, `MCContext`, `MCStreamer`, `MCSymbolELF`, `MCSectionELF`, `MCAsmInfo`, ELF constants from `llvm/BinaryFormat/ELF.h`, and `Triple` for arch/OS-specific flag/type rules.
- Integration role: parses ELF section declarations into `getELFSection(...)` calls with resolved type/flags/entry-size/group/linked-symbol/unique-id metadata; also emits symbol attributes and ELF-specific records like `.symver`, `.version` note contents, and `.size`.
- Risks/edge cases: section grammar is complex and stateful; compatibility behavior intentionally permits some repeated-section mismatches and target exceptions (`.eh_frame` on x86-64, MIPS `.debug_*`); flag parsing depends on target architecture; `.symver` temporarily changes lexer `@` behavior; `.pushsection` can parse a subsection expression before flags; diagnostics rely on subtle ordering in `parseSectionArguments`.
- Study notes: this is the main reference for LLVM’s ELF `.section` grammar, including GNU/Solaris variants, group/comdat handling, SHF/section-type inference, and consistency checks after `switchSection`; also shows reuse of base helper `maybeParseUniqueID` from `MCAsmParserExtension`.

## `sources/llvm-project/llvm/lib/MC/MCParser/GOFFAsmParser.cpp`
- Purpose: minimal GOFF parser extension scaffold.
- Important symbols/configuration: `GOFFAsmParser`, `addDirectiveHandler`, `Initialize`, and factory `createGOFFAsmParser()`.
- Dependencies: only includes `MCAsmParserExtension.h`; no GOFF-specific parser logic is present in the visible file.
- Integration role: currently acts as a placeholder extension object so the parser framework can instantiate a GOFF-specific extension even though it registers no directives yet.
- Risks/edge cases: no custom behavior means GOFF syntax support must come from elsewhere or is unimplemented here; future additions will need to preserve the extension initialization pattern.
- Study notes: useful mainly as a template showing the minimal extension shape and factory hookup.

## `sources/llvm-project/llvm/lib/MC/MCParser/LFIAsmParser.cpp`
- Purpose: parser extension for LFI rewrite control directives, allowing assembly source to toggle an `MCLFIRewriter`.
- Important symbols/configuration: `LFIAsmParser`, stored `MCLFIRewriter *Rewriter`, handlers for `.lfi_rewrite_disable` and `.lfi_rewrite_enable`, and factory `createLFIAsmParser(MCLFIRewriter *)`.
- Dependencies: `MCLFIRewriter`, `MCAsmParserExtension`, parser/lexer helpers such as `checkForValidSection`, `AsmToken::EndOfStatement`, and `Lex()`.
- Integration role: exposes source-level toggles that affect a rewriter object rather than directly emitting streamer records; validates that directives appear in a valid section before calling `Rewriter->disable()` / `enable()`.
- Risks/edge cases: assumes `Rewriter` is non-null; directives reject any operands and are section-context-sensitive.
- Study notes: small but important example of parser extensions being used for transformation/rewrite control, not just object-format directives.

## `sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParser.cpp`
- Purpose: core implementation of shared `MCAsmParser` utilities: parser construction, target parser hookup, token/EOL helpers, generic error accumulation, repeated-item parsing, and simple symbol/expression helpers.
- Important symbols/configuration: global CLI option `AsmMacroMaxNestingDepth`; constructor storing `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`; helpers like `parseEOL`, `parseToken`, `parseIntToken`, `parseOptionalToken`, `check`, `TokError`, `Error`, `addErrorSuffix`, `parseMany`, `parseGNUAttribute`, and `parseSymbol`.
- Dependencies: `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`, `AsmLexer`, `MCTargetAsmParser`, `MCParsedAsmOperand`, command-line/debug support, and pending-error storage defined in the class interface.
- Integration role: this is shared parser infrastructure used by all target/object-format extensions; it centralizes token consumption conventions and the “pending errors” model that later layers query via `hasPendingError()`.
- Risks/edge cases: `Error` queues diagnostics instead of immediately aborting, so callers must respect pending-error state; `addErrorSuffix` mutates all queued errors; `parseGNUAttribute` looks suspicious in the visible code because it reuses the original `Tok` after lexing, so it is worth validating in full context.
- Study notes: this file is foundational for understanding parser control flow and diagnostics; downstream extensions largely build on `TokError`, `parseToken`, `parseSymbol`, and `parseEOL`.

## `sources/llvm-project/llvm/lib/MC/MCParser/MCAsmParserExtension.cpp`
- Purpose: shared base implementation for parser extensions, currently providing initialization, generic `.cg_profile` parsing, and ELF-style `unique` ID parsing support.
- Important symbols/configuration: `MCAsmParserExtension::Initialize`, `parseDirectiveCGProfile`, `maybeParseUniqueID`.
- Dependencies: `MCAsmParser`, `MCContext`, `MCExpr`/`MCSymbolRefExpr`, `AsmLexer`, `MCStreamer`, and integer range helper `isUInt<32>`.
- Integration role: reusable logic consumed by multiple format parsers; e.g. Darwin/ELF delegate `.cg_profile` handling to this base, and ELF uses `maybeParseUniqueID` inside `.section` parsing.
- Risks/edge cases: `parseDirectiveCGProfile` constructs symbol refs directly from parsed identifiers without extra semantic validation here; `maybeParseUniqueID` is strict about syntax (` , unique , <abs expr>`) and rejects negative, oversized, or all-ones values.
- Study notes: good example of what LLVM factors into the extension base when syntax is format-agnostic but still assembler-directive-specific.

## `sources/llvm-project/llvm/lib/MC/MCParser/MCTargetAsmParser.cpp`
- Purpose: target-parser support code for instruction/directive parsing, including subtarget-state copying and directive dispatch compatibility logic.
- Important symbols/configuration: `MCTargetAsmParser` constructor/destructor, `copySTI`, `getSTI`, `parseDirective(AsmToken)`, and `areEqualRegs`.
- Dependencies: `MCSubtargetInfo`, `MCInstrInfo`, `MCContext`, `MCObjectStreamer`, `MCRegister`, current parser/token accessors inherited from the class interface.
- Integration role: sits between the generic assembler parser and target-specific parsers; `parseDirective` adapts old `ParseDirective` behavior into `ParseStatus` by checking both return value and token-consumption side effects, while `copySTI` safely forks subtarget state and starts a new object fragment when needed.
- Risks/edge cases: directive status disambiguation depends on lexer position comparison, so target parsers that consume tokens incorrectly can misreport `NoMatch` vs `Failure`; `copySTI` only creates a new fragment for object streamers with an existing fragment.
- Study notes: this file explains how LLVM preserves compatibility with older target parser interfaces and why subtarget changes during assembly need fragment boundaries to avoid mixed-STI emission.
