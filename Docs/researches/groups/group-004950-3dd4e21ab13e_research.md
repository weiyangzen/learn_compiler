## `sources/llvm-project/clang/lib/Lex/TokenConcatenation.cpp`
- Purpose: implements `TokenConcatenation`, the preprocessor-side spacing policy that decides when emitted tokens need whitespace so `-E` output re-lexes to the same token stream.
- Important symbols: `IsStringPrefix` recognizes literal prefixes (`L`, `u`, `U`, `u8`, raw forms) gated by `CPlusPlus11`; `IsIdentifierStringPrefix` checks whether an identifier token spells one of those prefixes without always materializing full spelling; `GetFirstChar` is a fast-path extractor; the constructor initializes `TokenInfo` bitflags (`aci_custom`, `aci_custom_firstchar`, `aci_avoid_equal`) by token kind and language mode.
- Core logic: `AvoidConcat` first exempts some module/header-unit annotation + `;` cases, then conservatively forces spaces for printable annotations, skips work if the original source had adjacent spellings, and otherwise dispatches by previous token kind to detect problematic merges such as identifiers + literals, number continuations, `>>`, `::`, `##`, `->*`, and C++20 `<=>`.
- Dependencies: tightly coupled to `Preprocessor`, `SourceManager`, `LangOptions`, `Token`, token kinds, and `CharInfo` helpers like `isDigit` / `isPreprocessingNumberBody`.
- Integration role: this is formatting correctness infrastructure for preprocessor output and macro-expanded text; it is not about parsing semantics directly, but preserving them after textual emission.
- Risks / study notes: behavior is intentionally conservative, so extra spaces are acceptable but missed spaces are correctness bugs; the per-token switch and constructor table must stay synchronized with evolving token kinds and new language features; C++11/17/20 branches materially change concatenation behavior.

## `sources/llvm-project/clang/lib/Lex/TokenLexer.cpp`
- Purpose: implements `TokenLexer`, the engine that lexes from macro bodies or synthetic token streams, expands macro arguments, performs token pasting/stringification, and remaps source locations for diagnostics and replay.
- Important symbols: the two `Init` overloads set up macro-backed vs raw token-stream lexing; `destroy` releases owned argument/token state; `ExpandFunctionArguments` performs macro-argument substitution including `#`, `##`, variadics, GNU/MSVC comma elision, and `__VA_OPT__`; `Lex` returns the next expanded token and can recurse into identifier handling; `pasteTokens` re-lexes concatenated spellings; `updateLocForMacroArgTokens` / `updateConsecutiveMacroArgTokens` compress macro-arg source locations into expansion chunks.
- Dependencies: `Preprocessor`, `MacroInfo`, `MacroArgs`, `Lexer`, `SourceManager`, diagnostics, `LangOptions`, and token/identifier abstractions. The file also depends on Clang’s delayed macro-token cache via `PP.cacheMacroExpandedTokens`.
- Integration role: this is a central preprocessor execution path. It bridges raw stored macro tokens to parser-visible tokens, preserving expansion provenance, handling dialect-specific extensions, and feeding identifiers back through `Preprocessor::HandleIdentifier`.
- Risks: this code mixes standard C99/C23/C++20 rules with GNU and MSVC compatibility branches, so regressions tend to be dialect-specific; `__VA_OPT__` placeholder handling and comma elision are subtle; token pasting re-lexes scratch buffers and must preserve diagnostics/source ranges; the source-location chunking helpers are performance-sensitive and explicitly manage SLoc address-space pressure.
- Study notes: `Lex` only disables a macro after function-like argument pre-expansion is done; pasted identifiers are reclassified from `raw_identifier` via `LookUpIdentifierInfo`; invalid pastes can downgrade to extensions in Microsoft mode, including the `/##/` comment-paste behavior.

## `sources/llvm-project/clang/lib/Lex/UnicodeCharSets.h`
- Purpose: declares static Unicode range tables used by the lexer for identifier and whitespace classification.
- Important symbols/configuration: `XIDStartRanges` and `XIDContinueRanges` encode Unicode 18.0 identifier properties; `MathematicalNotationProfileIDStartRanges` / `...ContinueRanges` add Clang’s mathematical-notation extension; `C11AllowedIDCharRanges`, `C99AllowedIDCharRanges`, and corresponding disallowed-initial tables encode language-standard constraints for universal-character-name identifiers; `UnicodeWhitespaceCharRanges` lists non-ASCII whitespace.
- Dependencies: only includes `llvm/Support/UnicodeCharRanges.h`; data is consumed elsewhere by lexer/identifier-validation code.
- Integration role: this is static binary/tooling data, not executable logic. It defines the accepted character universe for lexing identifiers and whitespace across language modes.
- Risks: table correctness and Unicode-version alignment are the main issues; because these arrays are compiled into the binary, updates change lexer behavior and may affect compatibility, diagnostics, and performance/memory footprint.
- Study notes: `XID_Continue` intentionally excludes code points already present in `XID_Start` to save space; comments document which ranges are standards-based versus Clang extensions.

## `sources/llvm-project/clang/lib/Options/CMakeLists.txt`
- Purpose: builds the `clangOptions` library.
- Important configuration: sets `LLVM_LINK_COMPONENTS` to `Option` and `Support`; `add_clang_library(clangOptions ...)` compiles `DriverOptions.cpp` and `OptionUtils.cpp`; declares generated-header dependencies on `ClangDriverOptions` and `target_parser_gen`; links against `clangBasic` and `${system_libs}`.
- Dependencies: this target depends on LLVM option-parsing support plus generated option tables.
- Integration role: provides the driver/options support library used by Clang frontends and tools for command-line option metadata and utilities.
- Risks / study notes: build correctness depends on generated artifacts being available before compilation; the comment notes `target_parser_gen` is included transitively, so include-chain assumptions matter.

## `sources/llvm-project/clang/lib/Options/DriverOptions.cpp`
- Purpose: instantiates Clang’s driver option table from generated option definitions.
- Important symbols: repeated inclusion of `clang/Options/Options.inc` under different macros emits the string table, value table, prefix tables/unions, and `InfoTable`; `DriverOptTable` subclasses `PrecomputedOptTable`; `clang::getDriverOptTable()` returns a function-local static singleton.
- Dependencies: `clang/Options/Options.h`, LLVM `OptTable`, and the generated `Options.inc`.
- Integration role: this is the concrete registration point that turns declarative option definitions into a runtime `OptTable` consumed by the driver and argument-parsing layers.
- Risks / study notes: behavior is almost entirely data-driven by `Options.inc`; macro include order must remain consistent with LLVM’s option-table generation conventions; singleton construction is intentionally lazy and immutable.

## `sources/llvm-project/clang/lib/Options/OptionUtils.cpp`
- Purpose: provides helper parsers and path utilities for command-line options.
- Important symbols: `getLastArgIntValueImpl` underlies `getLastArgIntValue` and `getLastArgUInt64Value`; `parseMPreferVectorWidthOption` validates `-mprefer-vector-width=` allowing `"none"` or a decimal integer; `getRefinementStep` parses the optional `:<digit>` suffix used by reciprocal options; `parseMRecipOption` validates, canonicalizes, and de-duplicates `-mrecip` spellings including negation and implicit float-suffix expansion; `GetResourcesPath` computes Clang’s resource directory from either a binary path or `argv[0]`/`MainAddr`.
- Dependencies: diagnostics, version/config macros (`CLANG_RESOURCE_DIR`, `CLANG_INSTALL_LIBDIR_BASENAME`, `CLANG_VERSION_MAJOR_STRING`), LLVM `ArgList`, filesystem/path helpers.
- Integration role: sits between raw driver arguments and downstream compilation configuration, and also centralizes resource-directory path construction so module hashes and related consumers use identical strings.
- Risks: option parsing is deliberately strict and emits driver diagnostics on malformed inputs; `parseMRecipOption` has nontrivial normalization rules that can reject duplicates/ambiguous suffixes; resource-path computation is platform/layout sensitive, and the comment explicitly warns that string normalization affects embedded module hashes.
- Study notes: the resource path logic distinguishes configured absolute vs relative resource dirs and otherwise derives `../lib/clang/<major>` from the executable or library location.

## `sources/llvm-project/clang/lib/Parse/CMakeLists.txt`
- Purpose: builds the `clangParse` library.
- Important configuration: sets LLVM link components for parser-facing frontend/MC support (`FrontendHLSL`, `FrontendOpenMP`, `MC`, `MCParser`, `Support`, `TargetParser`); compiles the parser implementation split across many `Parse*.cpp` files plus `Parser.cpp`; links `clangAST`, `clangBasic`, `clangLex`, and `clangSema`; depends on generated `omp_gen` and `ClangDriverOptions`.
- Dependencies: parser library depends on lexer, semantic analysis, AST, and generated OpenMP/driver option artifacts.
- Integration role: this is the parser layer assembly target between tokenization and semantic actions.
- Risks / study notes: file list shows broad feature coverage (C++, ObjC, HLSL, OpenMP/OpenACC, reflection, asm), so target composition changes can affect feature availability and link dependencies.

## `sources/llvm-project/clang/lib/Parse/ParseAST.cpp`
- Purpose: implements the top-level `clang::ParseAST` entrypoints that drive parsing of a translation unit with `Sema` and an `ASTConsumer`.
- Important symbols: `ResetStackCleanup` and `PrettyStackTraceParserEntry` improve crash recovery/stack traces; the public `ParseAST(Preprocessor&, ASTConsumer*, ASTContext&, ...)` constructs `Sema`; the `ParseAST(Sema&, ...)` overload enables statistics, initializes template-instantiation callbacks, creates `Parser`, enters the main source file, runs the top-level declaration loop, handles weak top-level decls, finalizes callbacks, and optionally prints stats.
- Dependencies: `Parser`, `Sema`, `Preprocessor`, `ASTConsumer`, `ExternalASTSource`, code completion, template-instantiation callbacks, LLVM crash-recovery and time-tracing support.
- Integration role: this is the orchestration layer for the frontend parse phase, connecting preprocessing, parsing, semantic actions, consumers, profiling, and crash-safety.
- Risks: callback initialization/finalization is manually managed here because `Sema` finalization is not guaranteed under `-disable-free`; `HaveLexer` guards edge cases such as PCH-through-header scenarios; early `HandleTopLevelDecl` failure aborts parsing.
- Study notes: the timed scope is labeled `"Frontend"` and can attach the main file’s real path in verbose mode; parsing runs under a `PotentiallyEvaluated` expression context for top-level constructs.

## `sources/llvm-project/clang/lib/Parse/ParseCXXInlineMethods.cpp`
- Purpose: implements delayed parsing and token capture for C++ inline member functions, default member initializers, delayed attributes, delayed pragmas, and related class-scope re-entry machinery.
- Important symbols: `ParseCXXDeletedFunctionMessage` and `SkipDeletedFunctionBody` handle `= delete("msg")`; `ParseCXXInlineMethodDef` builds the member decl, handles `=delete` / `=default`, optional body skipping, delayed-template parsing, or caches the body into `LexedMethod`; `ParseCXXNonStaticMemberInitializer` captures in-class member initializer tokens; the `LateParsed*` hierarchy and `LateParsedClass` dispatch later parsing stages; `ReenterTemplateScopeRAII` / `ReenterClassScopeRAII` restore template/class scopes for delayed work.
- Core delayed-parsing flow: `ParseLexedMethodDeclarations` replays cached default args and exception specs with synthetic EOF sentinels and re-entered function/template scopes; `ParseLexedMethodDef` replays cached method bodies into the token stream and parses ctor initializers / try blocks / statement bodies; `ParseLexedMemberInitializer`, `ParseLexedAttribute`, and `ParseLexedPragma` do the same for other deferred constructs.
- Dependencies: heavily coupled to `Parser`, `Preprocessor` token-stream reinjection, `Sema` scope/context RAII helpers, `DeclSpec`, token caching types, and diagnostics.
- Integration role: this file is the parser’s mechanism for handling class members whose full parse must be deferred until more context is available, especially in templates and class scopes.
- Risks: correctness depends on faithfully caching tokens and restoring scope/state; synthetic `tok::eof` sentinels are used throughout as replay terminators, so mismatches can desynchronize parsing; constructor-initializer and initializer caching contain heuristic/template-disambiguation logic and tentative parses, which are fragile around commas, angle brackets, lambdas, and malformed code.
- Study notes: `ConsumeAndStoreUntil`, `ConsumeAndStoreFunctionPrologue`, `ConsumeAndStoreConditional`, and `ConsumeAndStoreInitializer` are general token-capture helpers with balance tracking and recovery heuristics; delayed parsing explicitly enables `this` in contexts like default member initializers and exception specifications where the standard permits it.
