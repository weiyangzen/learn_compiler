## `sources/llvm-project/llvm/lib/MC/MCParser/AsmParser.cpp`

Core generic assembler parser for LLVM MC. `AsmParser` derives from `MCAsmParser` and owns statement parsing, expression parsing, directive dispatch, macro expansion, conditional assembly state, include/incbin handling, DWARF/CodeView/CFI directive parsing, MS inline asm rewriting, and final validation/finalization. `HLASMAsmParser` is a z/OS SystemZ specialization that changes token-space handling and statement interpretation.

Important symbols and configuration:
- `AsmParser::Run()` is the top-level driver: initializes sections, primes the lexer, loops `parseStatement`, emits delayed diagnostics, validates unmatched conditionals and undefined locals, and finalizes `MCStreamer`.
- `DirectiveKind` plus `DirectiveKindMap` is the central generic directive registry. It covers data emission, section-independent directives, debug info, CFI, macros, conditionals, LTO discard, pseudo probes, and more.
- `ParseStatementInfo` carries parsed operands/opcode/rewrite state across statement parsing and target matching.
- Macro system state is split across `MacroInstantiation`, `ActiveMacros`, `MacroLikeBodies`, `MacrosEnabledFlag`, `AltMacroMode`, and `NumOfMacroInstantiations`.
- Expression parsing is precedence-based: `parsePrimaryExpr`, `parseExpression`, `parseBinOpRHS`, `getBinOpPrecedence`, with Darwin/GNU precedence variants.
- Debug/source mapping uses `CppHashInfoTy`, `enabledGenDwarfForAssembly()`, `.file/.loc` parsing, and `DiagHandler` to remap diagnostics after `# line "file"` comments.
- MS inline asm support depends on `AsmRewrite` generation in `parseMSInlineAsm`, later sorted by `rewritesSort`.

Dependencies and integration:
- Heavily coupled to `MCContext`, `MCStreamer`, `AsmLexer`, `MCTargetAsmParser`, `MCExpr` hierarchy, `MCSection`, `MCSymbol`, DWARF/CodeView helpers, and platform parser extensions created by `createCOFFAsmParser`, `createELFAsmParser`, `createDarwinAsmParser`, etc.
- `parseStatement` sequences parsing responsibility as: target parser directives, extension directives, then generic directives; normal instructions are parsed/matched through target hooks `parseInstruction` and `matchAndEmitInstruction`.
- Object-format specialization is injected in the constructor via `PlatformParser`; optional LFI rewriting is injected through `createLFIAsmParser`.

Risks and edge cases visible here:
- Extremely stateful control flow: macro nesting, include stacks, conditional stacks, and current buffer jumps interact through `CurBuffer`, `ActiveMacros`, and `TheCondStack`; bugs here are likely hard to diagnose.
- Macro expansion is lexical/textual, not AST-based; behavior depends on target/dialect (`IsDarwin`, `AltMacroMode`, `%expr`, angle-bracket strings, positional/named args).
- Directive surface is very large and centralized, so additions can easily miss validation/finalization paths or dialect-specific constraints.
- `parseDirectiveCVDefRange()` appears to return `true` even after successful emission in all switch arms, which reads like a likely bug or success/error inversion hazard.
- Diagnostics are sensitive to `CppHashInfo` buffer matching and macro instantiation context; wrong buffer transitions could misattribute errors.
- `.lto_discard` intentionally clears and rebuilds discard state, so its effect is per-directive occurrence, not cumulative across file lifetime.

Study notes:
- Start with `Run()`, `parseStatement()`, and `parseAndMatchAndEmitTargetInstruction()` to understand the parser pipeline.
- Then read expression parsing and macro code paths; they explain most nontrivial lexer/parser state transitions.
- Treat the directive handlers as clusters: data emission, debug info, CFI, macros, conditionals, MS inline asm.
- `HLASMAsmParser` is small but important: it shows how alternate statement grammars layer on the same generic backend.

## `sources/llvm-project/llvm/lib/MC/MCParser/CMakeLists.txt`

Build definition for the `LLVMMCParser` component library. It assembles the generic parser plus object-format and dialect extensions into a single LLVM library.

Important configuration:
- Sources include the generic engine (`AsmLexer.cpp`, `AsmParser.cpp`, `MCAsmParser.cpp`, `MCTargetAsmParser.cpp`) and format/dialect extensions (`COFFAsmParser.cpp`, `COFFMasmParser.cpp`, `DarwinAsmParser.cpp`, `ELFAsmParser.cpp`, `WasmAsmParser.cpp`, `XCOFFAsmParser.cpp`, `GOFFAsmParser.cpp`, `LFIAsmParser.cpp`, `MasmParser.cpp`).
- `ADDITIONAL_HEADER_DIRS` exposes `llvm/MC/MCParser`.
- `LINK_COMPONENTS` are `MC`, `Support`, and `TargetParser`, which matches the code’s dependence on MC infrastructure, diagnostics/utilities, and triple/target parsing.

Integration role:
- This file defines the compilation unit boundary for MC parser infrastructure. Adding a new parser extension requires source registration here or it will not be built into `LLVMMCParser`.

Risks and study notes:
- Missing a parser source here produces link/build omissions rather than local compile errors in the source file itself.
- The source list is a useful map of parser specialization layers: generic core, platform extensions, and MASM/LFI dialects.

## `sources/llvm-project/llvm/lib/MC/MCParser/COFFAsmParser.cpp`

COFF-specific `MCAsmParserExtension`. It plugs into the generic parser to own COFF section syntax, symbol-definition directives, relocation helpers, COMDAT/linkonce behavior, and Win64 SEH directives.

Important symbols and configuration:
- `COFFAsmParser::Initialize()` registers handlers for `.text/.data/.bss`, `.section/.pushsection/.popsection`, symbol-def directives (`.def/.scl/.type/.endef`), COFF relocation/index helpers (`.secrel32`, `.symidx`, `.secidx`, `.secnum`, `.secoffset`, `.rva`), weak directives, `.linkonce`, `.safeseh`, and SEH directives.
- `parseSectionFlags()` converts GNU-style flag strings to COFF `IMAGE_SCN_*` bits, including special handling for BSS/data/code/shared/discardable/read/write/not-readable/info.
- `parseSectionArguments()` parses COFF `.section` syntax, optional COMDAT type/symbol, and optional unique section IDs, then materializes sections through `MCContext::getCOFFSection`.
- SEH directives emit Windows unwind metadata via `MCStreamer` (`emitWinCFIStartProc`, `emitWinEHHandler`, `emitWinCFIAllocStack`, etc.).

Dependencies and integration:
- Depends on `MCAsmParserExtension` dispatch from `AsmParser`, `MCSectionCOFF`, COFF constants from `llvm/BinaryFormat/COFF.h`, `Triple` for ARM/Thumb 16-bit code section flagging, and streamer methods that serialize COFF-specific metadata.
- Uses generic parser helpers (`parseSymbol`, `parseAbsoluteExpression`, `parseMany`, `TokError`, `Error`) rather than duplicating low-level token logic.

Risks and edge cases:
- Section flag parsing is permissive in some areas and COFF-specific; incorrect flag combinations are diagnosed only for a few obvious conflicts.
- `.section` COMDAT parsing assumes particular token ordering and defaults to `IMAGE_COMDAT_SELECT_ANY` before explicit parsing; malformed mixed syntax is easy to trip.
- `.linkonce` mutates the current section in place and rejects associative COMDAT, so caller state matters.
- `.secrel32` and `.rva` have explicit offset range checks; out-of-range diagnostics are precise, but only absolute-expression forms shown here are supported.

Study notes:
- Read `Initialize()` first to see the COFF surface area.
- Then follow `parseSectionArguments()` and `parseSectionFlags()`; they explain most COFF section semantics.
- SEH handlers are thin wrappers over streamer emission, so unwind semantics mostly live elsewhere.

## `sources/llvm-project/llvm/lib/MC/MCParser/COFFMasmParser.cpp`

MASM-flavored COFF parser extension. It handles MASM-only directives and relaxed syntax on top of COFF output, especially procedures, segments, includelib/alias, and a minimal x64 unwind subset.

Important symbols and configuration:
- `Initialize()` registers MASM directives such as `.allocstack`, `.endprolog`, `alias`, `includelib`, `option`, `proc`, `endp`, `segment`, `ends`, simplified segment directives (`.code`, `.data`, `.data?`), and many ignored listing/processor directives.
- `parseDirectiveSegment()` maps MASM `SEGMENT` syntax into COFF sections, parsing alignment keywords (`byte/word/dword/para/page/align(n)`), aliasing, `readonly`, and section characteristics.
- `parseDirectiveProc()` defines a procedure symbol, marks it external/function-typed via `MCSymbolCOFF`, optionally starts WinCFI if `frame` is present, and emits the label.
- `CurrentProcedures` and `CurrentProceduresFramed` track nesting/matching for `proc`/`endp`.
- `parseDirectiveIncludelib()` emits `/DEFAULTLIB:<lib>` into `.drectve`, which is COFF/Windows-specific linker control.
- `parseDirectiveAlias()` parses angle-bracketed names and emits a weak reference alias.

Dependencies and integration:
- Also built as an `MCAsmParserExtension`, relying on generic parser services plus COFF streamer/section APIs.
- Uses `MCTargetAsmParser` only indirectly; most semantics here are format/dialect-specific and routed straight to `MCStreamer`.
- Shares COFF section creation with `MCContext::getCOFFSection` and uses `SectionKind` to derive defaults from segment class.

Risks and edge cases:
- Many MASM features are explicitly ignored or unsupported; accepted source may silently skip directives (`IgnoreDirective`) or fail on options like non-`none` prologue/epilogue macros.
- `parseDirectiveProc()` only partially models MASM procedure attributes; `far` is rejected, `near` is mostly ignored, and parameter/prototype semantics are absent.
- `SEGMENT` parsing keeps consuming tokens until EOL with loose structure; unexpected token kinds that do not match handled branches can fall through awkwardly.
- Procedure tracking is stack-based; mismatched `endp` names are diagnosed, but nested/abnormal control flow depends on correct source ordering.

Study notes:
- This file is best read as a compatibility shim, not a full MASM implementation.
- Focus on `segment`, `proc/endp`, and `includelib`; those are the key ABI/build-affecting behaviors visible here.
- Compare against `COFFAsmParser.cpp` to separate generic COFF semantics from MASM syntax adaptation.
