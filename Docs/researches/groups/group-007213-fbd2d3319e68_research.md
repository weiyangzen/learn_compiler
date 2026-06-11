## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.cpp`
- Implements `llvm::rc::RCParser`, turning a token stream into typed `RCResource`/`OptionalStmt` objects with LLVM `Expected`/`Error` propagation via local `RETURN_IF_ERROR` and `ASSIGN_OR_RETURN`.
- Top-level dispatch is `parseSingleResource()`: it handles unnamed `LANGUAGE`/`STRINGTABLE`, otherwise reads `name` + `type` and routes to resource-specific parsers such as `parseDialogResource`, `parseMenuResource`, `parseVersionInfoResource`, or `parseUserDefinedResource`.
- Integer expression parsing is a notable subsystem: `parseIntExpr1/2/3` implement RC arithmetic and the special `not` mask behavior via `IntWithNotMask`; precedence intentionally differs from C for `+ - & |`, matching RC semantics described in comments.
- Resource-specific parsing covers RC grammar details: memory flags (`parseMemoryFlags`), optional statements before blocks, control decoding for `DIALOG/DIALOGEX`, recursive menu parsing, `VERSIONINFO` fixed fields plus nested `BLOCK`/`VALUE`, and file-vs-inline user-defined resources.
- String/filename handling depends on token text, not normalized AST strings. `readFilename()` concatenates adjacent quoted string tokens and preserves a leading `L` marker using `StringSaver`.
- Integration role: this is the central grammar layer between tokenization (`RCToken`) and downstream consumers/visitors such as the resource writer.
- Risks: `readInt()` drops the `not` mask by returning only `RCInt`; callers that need exclusion semantics must use `parseIntExpr1()` directly. `parseStyleStmt()`/`parseExStyleStmt()` use `readInt()` rather than the richer mask-aware path. `readIntsWithCommas()` intentionally enforces commas more strictly than historical `rc.exe`. Most returned `StringRef`s are backed by the original token buffer or the parser’s `StringSaver`, so lifetime assumptions matter.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.h`
- Declares `RCParser`, its token cursor model (`Tokens`, `CurLoc`, `End`), and the public entrypoint `parseSingleResource()`.
- The header lays out the parser architecture cleanly: token readers (`readInt`, `readString`, `readTypeOrName`), expression parsers, optional-statement parsing, per-resource parsing, and `VERSIONINFO` helpers.
- `ParserError` is the parser-specific `llvm::ErrorInfo` type; it precomputes a human-readable message and maps failures to `std::errc::invalid_argument`.
- `OptStmtType` encodes grammar variants for ordinary resources vs `DIALOG` vs `DIALOGEX`, which controls which optional statements are accepted.
- `StringSaver Saver{Alloc}` is important configuration: the parser interns synthesized strings such as concatenated filenames and needs allocator-backed stable storage.
- Integration role: this file is the contract between tokenization and resource AST construction; downstream code only needs the parser interface and AST headers.
- Risks/study notes: returned AST nodes often contain `StringRef` slices into token storage or `Saver` storage, so parser/input lifetime must outlive consumers. `ParserError` stores iterators in addition to text, but visible code only exposes the formatted message.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.cpp`
- Provides logging/output helpers and static table definitions for the resource/statement AST declared in `ResourceScriptStmt.h`.
- Important data tables live here: accelerator flag names/values, menu flag names/values, `Control::SupportedCtls`, and `VersionInfoFixed` field-name lookup maps.
- `log()` methods make the AST inspectable in verbose mode from `llvm-rc.cpp`; they are not serialization logic, but they are the primary human-readable view of parsed resources.
- `Control::SupportedCtls` embeds default styles, control classes, and title requirements for dialog controls; the parser depends on this table for grammar decisions and default class mapping.
- `VersionInfoFixed::getFixedType()` normalizes field names via uppercase lookup in `StringMap`, and `isVersionType()` drives whether a fixed field expects 4 integers or 1.
- Integration role: shared runtime metadata and debug formatting for parser output and any visitor/debugging workflows.
- Risks: `MenuExResource::log()` prints `OptStatements->log(OS)` even though the constructor always builds an empty optional-statement list; that is consistent but highlights that MENUEX currently carries no parsed optional statements. Logging prints raw `StringRef`/numeric values and does not show all semantic transformations such as `not` masks.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.h`
- Defines the full RC AST and supporting value types: `RCInt`, `IntWithNotMask`, `IntOrString`, resource classes, optional statements, menu/dialog/version-info helpers, and the visitor-facing base types.
- `RCInt` preserves both numeric value and whether the literal carried an `L` suffix; arithmetic operators propagate the `Long` bit with OR semantics.
- `IntWithNotMask` models RC’s unusual `not` behavior: arithmetic updates both value and an exclusion mask, which is especially relevant for style expressions.
- `IntOrString` is a compact tagged union used throughout names/types/contents; it supports either numeric IDs or textual identifiers/strings.
- `RCResource` is the common base with `ResName`, `MemoryFlags`, visitor hooks, default flags, and resource-kind/type queries. `OptStatementsRCResource` factors shared handling for resources that carry an `OptionalStmtList`.
- The concrete resource classes expose the parser’s schema directly: accelerators, file resources (`BitmapResource`, `CursorResource`, `IconResource`, `HTMLResource`), recursive menus, string tables, dialogs/controls, user-defined resources, and `VersionInfoResource` with nested `VersionInfoBlock`/`VersionInfoValue`.
- Integration role: this is the in-memory ABI between parsing and emission/inspection. `ResourceVisitor` consumers depend on these exact classes and fields.
- Risks/study notes: many classes store `StringRef`, so AST lifetime is tied to token/input storage. `RCInt` and `IntWithNotMask` arithmetic has no explicit divide-by-zero checks. `CursorResource`/`IconResource` lack `getResourceType()` overrides in visible code, so consumers must use `getKind()`/type name unless another layer special-cases them.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.cpp`
- Implements lexical analysis for `.rc` files via a private `Tokenizer` and the exported `tokenizeRC(StringRef, bool IsWindres)`.
- Core behavior: skip whitespace, strip optional UTF-8 BOM, remove `//` and `/* */` comments, classify/consume tokens, normalize integers, and reinterpret `begin`/`end` identifiers as block tokens.
- Important token rules: identifiers allow `.`, `/`, `\`, and `-` after the first character; integers are autodetected with `StringRef::getAsInteger`; strings support optional `L` prefix and doubled `"` escaping inside literals.
- `trimIntString()` is a key compatibility switch: in non-windres mode it strips octal-looking leading zeroes so `rc.exe`-style literals are treated as decimal/hex rather than octal.
- Errors are surfaced as `StringError` with byte-position messages for invalid tokens, unterminated comments, bad strings, or oversized integers.
- Integration role: this is the only visible producer of `std::vector<RCToken>` consumed by `RCParser`.
- Risks: the tokenizer explicitly does not handle preprocessor directives and assumes preprocessing happened earlier. It only supports ASCII-compatible text reliably. Integer scanning greedily consumes alphanumerics, so malformed literals are rejected only after full-token validation.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.h`
- Declares `RCToken` and the exported `tokenizeRC` API.
- `RCToken::Kind` is generated from `ResourceScriptTokenList.def`, keeping token enumeration centralized between lexer and parser.
- `RCToken` stores only `StringRef` slices into the original input; `intValue()` reparses the token text on demand and `isLongInt()` inspects a trailing `L`.
- Helper predicates `isLowPrecedenceBinaryOp()` and `isHighPrecedenceBinaryOp()` are part of parser support, not generic token functionality.
- Integration role: shared lexical ABI between preprocessing/tokenization and AST parsing.
- Risks/study notes: token objects do not own memory, so the source buffer must remain alive while tokens/AST `StringRef`s are in use.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptTokenList.def`
- Central token list used by multiple `.h/.cpp` files through macro expansion.
- Splits tokens into long forms (`Invalid`, `Int`, `String`, `Identifier`, comment sentinels) and short single-character/operator forms (`{}`, `,`, arithmetic/bitwise ops, parentheses).
- `BlockBegin`/`BlockEnd` are dual-purpose: lexer also maps textual `BEGIN`/`END` identifiers to these kinds.
- Integration role: keeps token enum, parser diagnostics, verbose token-name printing, and lexer switch expansion synchronized.
- Study note: there is intentionally no token for preprocessor directives or keywords beyond `BEGIN/END`; most RC keywords remain plain identifiers and are interpreted by the parser.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceVisitor.h`
- Declares the visitor interface used by parsed RC resources and optional statements.
- The API is resource-centric: one pure virtual method per top-level resource kind plus one per optional statement kind (`CaptionStmt`, `LanguageResource`, `MenuStmt`, etc.).
- Integration role: downstream passes such as resource-file writing can operate on the AST without embedding parsing logic; AST nodes in `ResourceScriptStmt.h` dispatch into this interface via `visit()`.
- Design note: methods take concrete node pointers for statements but `const RCResource *` for most resource kinds, so type refinement is encoded by which method was called rather than by parameter type.
- Risk: adding a new resource/statement kind requires synchronized updates in the AST classes and all visitor implementations.

## `sources/llvm-project/llvm/tools/llvm-rc/WindresOpts.td`
- TableGen source for GNU `windres`-compatible option parsing in `llvm-rc`.
- Defines reusable multiclasses for long options, aliases, combined short/long forms, and flags; these expand into parser tables consumed via generated `WindresOpts.inc`.
- Important options visible here: input/output files and formats, preprocessor command/args, target, include/define/undefine forwarding, codepage/language, verbosity, help/version, `###`, `--use-temp-file`, and `--no-preprocess`.
- Integration role: this is build-time configuration feeding LLVM’s `OptTable` generation; `llvm-rc.cpp` relies on the generated IDs and tables for windres mode.
- Study note: option modeling captures GNU compatibility details, including aliasing (`--include`) and special preprocessor behavior toggles.

## `sources/llvm-project/llvm/tools/llvm-rc/llvm-rc.cpp`
- Main driver for `llvm-rc` and windres-compatible invocation. It covers CLI parsing, preprocessing, tokenization, parsing, resource writing, and `.res` to COFF conversion.
- There are two generated option-table stacks: normal `llvm-rc` options (`Opts.inc`) and GNU-compatible `windres` options (`WindresOpts.inc`). `isWindres()` selects mode from the executable name.
- `RcOptions` is the central runtime configuration object: preprocessing flags, target triple, input/output formats, include/codepage/language settings, dry-run/verbose mode, and writer parameters.
- `preprocess()` shells out to clang or a user-specified preprocessor, forwarding include/define options and optionally printing the exact command for `###`.
- `doRc()` is the RC compilation pipeline: preprocess if enabled, load file, `filterCppOutput`, `tokenizeRC`, optionally dump tokens, initialize `ResourceFileWriter`, emit an initial `NullResource` and default `LanguageResource`, parse resources one-by-one with `RCParser`, and finally flush deferred string tables.
- `doCvtres()` handles `.res -> .obj/.o` conversion using `object::WindowsResourceParser` and `writeWindowsResourceCOFF`, with explicit machine-type mapping from the selected target triple.
- Integration role: orchestration entrypoint tying together parser/AST/writer/object-library pieces; also the source of GNU windres compatibility behavior.
- Risks: preprocessing depends on external tool discovery and temp files. Only code pages `0`, `1252`, and `65001` are accepted. Some compatibility behavior is intentionally approximate, especially shell-style unescaping and input/output defaults. The pipeline assumes `filterCppOutput` and parser semantics are sufficient after preprocessing.

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMEHABIPrinter.h`
- Header-only implementation for printing ARM EHABI unwind data in `llvm-readobj`.
- `OpcodeDecoder` is a table-driven decoder over compact EHABI bytecode. `ring()` maps masked opcode patterns to decode routines that print textual unwind actions such as stack adjustment, register pops, and finish/spare/reserved markers.
- `PrinterContext<ET>` is the ELF-format-specific driver. It locates `.ARM.exidx` sections, decodes index entries, resolves functions/symbols, follows relocations for relocatable objects, and prints either inline compact-model opcodes or out-of-line exception tables.
- Important helpers: `PREL31()` for sign-extending place-relative offsets, `FunctionAtAddress()`, `FindExceptionTable()`, `findSectionContainingAddress()`, and `PrintExceptionTable()` for compact vs generic model handling.
- Integration role: used by `llvm-readobj` to inspect ABI-level unwind metadata for ARM ELF objects; depends on `ELFFile`, `ScopedPrinter`, and `llvm/Support/ARMEHABI.h` constants.
- Risks/study notes: much logic assumes specific relocation/layout conventions, especially for relocatable objects. Several failure paths consume/report errors minimally. `Opcodes[OI ^ 3]` reveals endian/word-order-sensitive decoding that is easy to misread without the EHABI byte layout in mind.

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.cpp`
- Implements Windows-on-ARM and ARM64 unwind-info decoding for `llvm-readobj`.
- The file has two main roles: pretty-printing `ARM::WinEH::ReturnType`, and implementing `ARM::WinEH::Decoder`, which understands `.pdata` runtime-function records and `.xdata` unwind bytecode.
- Decoder design is table-driven for both 32-bit ARM (`Ring`) and ARM64 (`Ring64`). Each opcode routine prints the unwind operation as a synthesized assembly-like effect and advances the decode cursor.
- Symbol/section resolution is substantial infrastructure here: `getSectionContaining`, `getSymbol`, relocation-based `getRelocatedSymbol`, `getPreferredSymbol`, and `getSymbolForLocation` bridge raw RVAs/offsets to human-readable names.
- `dumpXDataRecord()` parses exception-data headers, epilogue scopes, handler metadata, and unwind bytecode. `dumpPackedEntry`, `dumpPackedARM64Entry`, and `dumpUnpackedEntry` cover the different runtime-function encodings.
- Integration role: architecture-specific inspection backend for `llvm-readobj` COFF unwind metadata, directly reflecting Windows ARM/ARM64 ABI encodings.
- Risks: many code paths treat malformed metadata as fatal usage errors. The decoder prints semantics rather than executing validation, so “reserved”/“invalid” outputs are best-effort diagnostics. Several routines rely on exact bitfield conventions from `llvm/Support/ARMWinEH.h`; the visible code is tightly coupled to that ABI layout.

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.h`
- Declares the `ARM::WinEH::Decoder` interface and its opcode-decoding machinery.
- The class encapsulates `ScopedPrinter`, output stream, architecture mode (`isAArch64`), decode tables (`Ring`, `Ring64`), opcode handlers, symbol/section lookup helpers, and high-level dump routines for `.pdata`/`.xdata`.
- Public surface is intentionally small: construct with printer + architecture flag, then call `dumpProcedureData(const COFFObjectFile&)`.
- Integration role: separates the unwind-printer implementation from the main `llvm-readobj` driver while exposing just enough for architecture-specific dispatch.
- Study note: the header documents the full decoding surface area and makes the ARM vs ARM64 opcode families explicit; most complexity lives in the `.cpp` implementation.

## `sources/llvm-project/llvm/tools/llvm-readobj/CMakeLists.txt`
- Build script for the `llvm-readobj` tool.
- Declares link-time component dependencies: `BinaryFormat`, DWARF/CodeView debug info, `Demangle`, `Object`, `Option`, `Support`, and `TargetParser`.
- Generates option-parser sources from `Opts.td` into `Opts.inc` via `tablegen`, with public target `ReadobjOptsTableGen`.
- Builds `llvm-readobj` from the listed source set, including `ARMWinEHPrinter.cpp`; `ARMEHABIPrinter.h` is header-only and therefore not listed as a compilation unit.
- Integration role: this is the build-time wiring that makes unwind printers part of the `llvm-readobj` executable and installs compatible symlinks (`llvm-readelf`, optionally `readelf`).
- Study note: `GENERATE_DRIVER` and `setup_host_tool` show this tool participates in LLVM’s standard driver/build infrastructure rather than being a standalone custom binary.
