## `sources/llvm-project/clang/include/clang/Lex/DependencyDirectivesScanner.h`
- Purpose: declares a reduced preprocessor scan path that extracts only dependency-relevant directives from source, intended to minimize work for include/dependency discovery.
- Key symbols: `dependency_directives_scan::Token` stores source offsets, length, `tok::TokenKind`, and flags; `DirectiveKind` enumerates tracked directives and C++20/module forms; `Directive` groups token slices by directive kind.
- Entry points: `scanSourceForDependencyDirectives`, `printDependencyDirectivesAsSource`, `scanInputForCXX20ModulesUsage`, `isPreprocessedModuleFile`, plus abstract `DependencyDirectivesGetter` for per-file retrieval.
- Dependencies/integration: tied to `SourceLocation`, clang token kinds, diagnostics, and `FileManager`; `Lexer` explicitly includes this header, so dependency-scanning mode is part of normal lexing infrastructure.
- Risks/study notes: token/directive payloads are offset-based views into original input, so consumers must preserve source buffer lifetime and correctly interpret `tokens_present_before_eof` / `pp_eof`; only interface is visible here, not scanning rules.

## `sources/llvm-project/clang/include/clang/Lex/DirectoryLookup.h`
- Purpose: models one include-search entry in header lookup order, covering normal directories, frameworks, and Apple header maps.
- Key symbols: `DirectoryLookup::LookupType_t`, discriminated union `DLU` (`DirectoryEntryRef` or `HeaderMap*`), bitfields for `DirCharacteristic`, `LookupType`, and `SearchedAllModuleMaps`.
- Core API: `LookupFile(...)` is the main resolver for one search entry, with outputs for search path, relative path, framework state, suggested module ownership, headermap remapping, and file opening behavior; `DoFrameworkLookup` is the framework-specific helper.
- Dependencies/integration: tightly coupled to `HeaderSearch`, `ModuleMap`, `HeaderMap`, `FileManager`, `SourceManager`, and module-awareness during include resolution.
- Risks/study notes: API has many out-parameters and mode flags, so call-site correctness matters; the union is manually discriminated by `LookupType`, making misuse of `getDir`/`getHeaderMap` a structural hazard if invariants break.

## `sources/llvm-project/clang/include/clang/Lex/ExternalPreprocessorSource.h`
- Purpose: abstract extension point for lazily supplying preprocessor state, especially macro/identifier/module data from serialized sources such as AST/PCH readers.
- Key symbols: `ExternalPreprocessorSource` virtual interface with `ReadDefinedMacros`, `updateOutOfDateIdentifier`, `GetIdentifier`, and `getModule`.
- Important helper: `LazyIdentifierInfoPtr` stores either an `IdentifierInfo*` or a 63-bit identifier ID in one `uint64_t`, tagged by the low bit.
- Dependencies/integration: used by `HeaderFileInfo` in `HeaderSearch` to lazily resolve controlling macros; also bridges preprocessor state with external module/identifier stores.
- Risks/study notes: `LazyIdentifierInfoPtr` assumes pointer low-bit availability and 63-bit IDs; callers must respect `isID()`/`isValid()` before dereferencing or decoding.

## `sources/llvm-project/clang/include/clang/Lex/HLSLRootSignatureTokenKinds.def`
- Purpose: X-macro token database for the HLSL root signature DSL, defining tokens, keywords, punctuators, and multiple enum namespaces in one reusable table.
- Key content: generic macros `TOK`, `PUNCTUATOR`, `KEYWORD`, `ENUM`, plus category-specific wrappers such as `ROOT_FLAG_ENUM`, `FILTER_ENUM`, `STATIC_SAMPLER_FLAG_ENUM`.
- Integration role: included by `LexHLSLRootSignature.h` to generate `RootSignatureToken::Kind` and token-to-diagnostic text; likely reused by parser code elsewhere.
- Configuration detail: duplicate semantic names are handled by category-specific wrappers, notably `DESCRIPTOR_RANGE_FLAG_ENUM_ON/OFF` to avoid enum collisions.
- Risks/study notes: editing this file changes generated enums and diagnostic spellings globally; because it is macro-driven, include-order and predefinition hygiene matter.

## `sources/llvm-project/clang/include/clang/Lex/HeaderMap.h`
- Purpose: declares support for Apple header maps, a compact include indirection format behaving like a directory of symlinks.
- Key symbols: `HeaderMapImpl` owns the backing `MemoryBuffer`, byte-swap state, and reverse lookup cache; `HeaderMap` is the public wrapper with factory `Create`.
- Core API: `checkHeader`, `forEachKey`, `lookupFilename`, `reverseLookupFilename`, `getFileName`, and `dump`.
- Dependencies/integration: depends on `HeaderMapTypes.h`, LLVM `MemoryBuffer`, `StringMap`, and `FileManager`; `DirectoryLookup` and `HeaderSearch` consume `HeaderMap` during include resolution.
- Risks/study notes: returned `StringRef`s are buffer-backed; byte order handling is explicit, so malformed or cross-endian files are an important implementation concern not shown here.

## `sources/llvm-project/clang/include/clang/Lex/HeaderMapTypes.h`
- Purpose: defines the on-disk binary layout constants and structs for header map files.
- Key symbols: `HMAP_HeaderMagicNumber`, `HMAP_HeaderVersion`, `HMAP_EmptyBucketKey`, plus POD structs `HMapBucket` and `HMapHeader`.
- Integration role: low-level ABI contract consumed by `HeaderMapImpl`; comments document bucket array followed by string pool at `StringsOffset`.
- Dependencies: standalone except for `<cstdint>`, making it safe for binary-format code and serialization helpers.
- Risks/study notes: this is binary-tooling relevant: field sizes/order are format-defining, so changes are ABI-breaking for existing `.hmap` files.

## `sources/llvm-project/clang/include/clang/Lex/HeaderSearch.h`
- Purpose: central include resolution and module/header ownership manager for the preprocessor.
- Key state: search paths (`SearchDirs`, `AngledDirIdx`, `SystemDirIdx`), caches (`LookupFileCache`, `FrameworkMap`, header-map index), per-file state (`HeaderFileInfo`), module-map tracking, and external sources for lazy metadata.
- Important types/APIs: `HeaderFileInfo` tracks include/import/pragma-once/module-membership/controlling-macro bits; `LookupFile`, `LookupSubframeworkHeader`, `ShouldEnterIncludeFile`, `findModuleForHeader`, module-map parsing/loading, cached module filename helpers, search-dir iterators/ranges, and include suggestion helpers.
- Dependencies/integration: sits between `Preprocessor`, `Lexer`, `FileManager`, `SourceManager`, `DirectoryLookup`, `HeaderMap`, `ModuleMap`, `HeaderSearchOptions`, and optional external/PCH-backed metadata sources.
- Risks/study notes: this header exposes a very stateful subsystem with many caches and coupled invariants; header inclusion behavior, module ownership, VFS usage tracking, and implicit module discovery all converge here, so implementation order and cache invalidation are likely the main complexity.

## `sources/llvm-project/clang/include/clang/Lex/HeaderSearchOptions.h`
- Purpose: configuration container for constructing and hashing header-search/module-loading behavior.
- Key symbols: `frontend::IncludeDirGroup`, `HeaderSearchOptions::Entry`, `SystemHeaderPrefix`, and a large set of flags controlling builtin/system include use, module cache behavior, validation, hashing strictness, pruning, lazy loading, and VFS overlays.
- Important configuration: `UserEntries`, `SystemHeaderPrefixes`, `Sysroot`, module cache paths, prebuilt module file/path maps, `ModulesIgnoreMacros`, and toggles such as `ImplicitModuleMaps`, `ModulesStrictContextHash`, `ModulesSerializeOnlyPreprocessor`.
- Integration role: consumed by `HeaderSearch` initialization and module cache path helpers; `addHash` overloads make `Entry` and `SystemHeaderPrefix` part of deterministic cache/hash computation.
- Risks/study notes: many booleans directly affect PCM reuse/validation semantics; mismatched option hashing or inconsistent defaults would lead to subtle module cache correctness issues.

## `sources/llvm-project/clang/include/clang/Lex/LexDiagnostic.h`
- Purpose: compatibility/shim header that re-exports `clang/Basic/DiagnosticLex.h` under the `clang/Lex` include path.
- Key content: no new declarations, only include forwarding.
- Integration role: preserves include layering or legacy include sites in lexer-related code.
- Risks/study notes: no behavior here; any diagnostics taxonomy lives in `DiagnosticLex.h`, not this wrapper.

## `sources/llvm-project/clang/include/clang/Lex/LexHLSLRootSignature.h`
- Purpose: declares token and lexer support for the HLSL root signature mini-language.
- Key symbols: `hlsl::RootSignatureToken` with generated `Kind`, source offset `LocOffset`, and deferred numeric spelling storage; stream insertion overload maps token kinds to diagnostic text via the `.def` table.
- Core API: `RootSignatureLexer` exposes `consumeToken`, `peekNextToken`, `isEndOfBuffer`; internal state is just `StringRef Buffer`, `LocOffset`, and optional cached `NextToken`.
- Dependencies/integration: uses `DiagnosticBuilder`, `StringSwitch`, LLVM small vectors, and the X-macro token table; intended to feed HLSL parsing/diagnostics elsewhere.
- Risks/study notes: numeric parsing is deferred by storing `NumSpelling`, so lexer/parser contract matters; `isspace` is used via `take_while`, which assumes C-locale character classification semantics.

## `sources/llvm-project/clang/include/clang/Lex/Lexer.h`
- Purpose: main C-family lexer interface, supporting normal preprocessing lexing, raw lexing, pragma lexing, dependency-directive lexing, token spelling/location utilities, and preamble computation.
- Key state: buffer pointers (`BufferStart`, `BufferPtr`, `BufferEnd`), source position (`FileLoc`), `LangOptions` reference, line/comment/pragma modes, extended token mode, conflict-marker tracking, and optional dependency-directive token stream.
- Major APIs: constructors for PP-managed and raw lexers, `Lex`, `LexFromRawLexer`, token/comment/whitespace retention controls, `ReadToEndOfLine`, diagnostics/location helpers, extensive static utilities (`getSpelling`, `getRawToken`, `ComputePreamble`, macro-expansion location helpers, source extraction).
- Dependencies/integration: directly bound to `PreprocessorLexer`, `Preprocessor`, clang `Token`, `LangOptions`, `SourceManager`, and dependency scanning infrastructure; this is a core frontend boundary.
- Risks/study notes: many correctness-sensitive cases are surfaced here: trigraphs, escaped newlines, UCN/UTF-8 identifiers, raw/source spellings, macro location mapping, include completion, and conflict markers. The header shows large API breadth; implementation complexity will be in the unseen `.cpp`.

## `sources/llvm-project/clang/include/clang/Lex/LiteralSupport.h`
- Purpose: declares semantic parsers/helpers for preprocessing literals after tokenization.
- Key APIs: `expandUCNs`, `isFunctionLocalStringLiteralMacro`, `tokenIsLikeStringLiteral`; `NumericLiteralParser`, `CharLiteralParser`, and `StringLiteralParser`.
- Important parser state: numeric parser tracks radix, suffix positions, exponent/period/fixed-point/user-defined suffix state, and target-dependent classification bits; string parser handles concatenation, char width, Pascal strings, evaluated vs unevaluated decoding, and UDL suffix token/offset tracking.
- Dependencies/integration: needs `SourceManager`, `DiagnosticsEngine`, `Preprocessor`, `TargetInfo`, and token kinds; used after lexing to turn raw spelling into semantic literal values.
- Risks/study notes: correctness is highly language-mode and target dependent; APIs expose overflow/error reporting rather than throwing, so callers must inspect `hadError`, suffix validity, and conversion status carefully.

## `sources/llvm-project/clang/include/clang/Lex/MacroArgs.h`
- Purpose: runtime container for one function-like macro invocation’s actual arguments, both unexpanded and lazily pre-expanded.
- Key representation: final class using `llvm::TrailingObjects<MacroArgs, Token>`; stores concatenated raw argument tokens with `eof` separators, `VarargsElided`, cached pre-expanded token vectors, freelist link `ArgCache`, and expected argument count.
- Core API: `create`, `destroy`, `ArgNeedsPreexpansion`, `getUnexpArgument`, `getArgLength`, `getPreExpArgument`, `invokedWithVariadicArgument`, and `StringifyArgument`.
- Dependencies/integration: closely tied to `MacroInfo`, `Preprocessor`, and token stream expansion behavior in macro substitution.
- Risks/study notes: token storage layout is compact but manual; callers rely on sentinel EOF tokens and PP-managed allocation/recycling, so lifetime bugs or separator miscounts would corrupt expansions.

## `sources/llvm-project/clang/include/clang/Lex/MacroBase.h`
- Purpose: provides LLVM `PointerLikeTypeTraits` specializations for `clang::MacroInfo*` and `const MacroInfo*`.
- Key detail: declares `NumLowBitsAvailable = 2`, enabling packed pointer/int storage in LLVM containers such as `PointerIntPair`.
- Integration role: foundational support for macro-related compact data structures elsewhere, especially in `MacroDefinition` and similar pointer-tagged storage.
- Risks/study notes: the low-bit availability assumption is an ABI/layout contract with allocator alignment; if violated, pointer tagging breaks.

## `sources/llvm-project/clang/include/clang/Lex/MacroInfo.h`
- Purpose: defines macro definition/history abstractions: `MacroInfo`, `MacroDirective` and subclasses, `ModuleMacro`, `ModuleMacroInfo`, and `MacroDefinition`.
- `MacroInfo` state: source locations, parameter list, replacement tokens, definition length cache, function-like/variadic/builtin/comma-pasting flags, usage/redefinition/header-guard tracking, and enable/disable state for recursion prevention.
- History model: `MacroDirective` chains represent define/undef/visibility events per identifier; `DefInfo` walks to the active definition and retains undef/publicity context; module exports are represented separately by `ModuleMacro` override graphs.
- Integration role: this is the core preprocessor macro metadata layer, consumed by expansion, diagnostics, module import/export handling, and header-guard optimization.
- Risks/study notes: multiple overlapping notions of “current definition” exist here (local directives, imported module macros, ambiguity); consumers must distinguish lexical history from effective active macro state.

## `sources/llvm-project/clang/include/clang/Lex/ModuleLoader.h`
- Purpose: abstract interface for loading named modules and global module indexes, with a small result wrapper describing non-success variants.
- Key symbols: `ModuleIdPath`, `ModuleLoadResult` (`Normal`, `MissingExpected`, `ConfigMismatch`), `ModuleLoader` virtual API, and `TrivialModuleLoader` no-op implementation.
- Core API: `loadModule`, `createModuleFromSource`, `makeModuleVisible`, `loadGlobalModuleIndex`, `lookupMissingImports`, plus helper `getFlatNameFromPath`.
- Dependencies/integration: bridges lexer/preprocessor import handling with actual module build/load machinery; depends on `clang::Module`, identifier paths, and source locations.
- Risks/study notes: `ModuleLoadResult` distinguishes failure classes without exceptions, so callers need to inspect both pointer and kind; `HadFatalFailure` is mutable shared state that likely influences later recovery behavior.

## `sources/llvm-project/clang/include/clang/Lex/ModuleMap.h`
- Purpose: declares the in-memory model and loader-facing operations for module maps, associating headers/directories/module declarations with `clang::Module` objects.
- Key types: `ModuleMapCallbacks`, `ModuleHeaderRole`, `KnownHeader`, and extensive internal maps for headers, umbrellas, inferred directories, loaded/parsed module maps, cached module loads, and additional module map files.
- Major APIs: module/header lookup (`findModuleForHeader`, `findAllModulesForHeader`), module creation/inference (`findOrCreateModule`, `inferFrameworkModule`, C++20 module unit/header unit creation), module-map parsing/loading, export/use/conflict resolution, umbrella/header registration, and canonical module-map file identity helpers.
- Dependencies/integration: one of the major coordination points between `HeaderSearch`, `SourceManager`, `DiagnosticsEngine`, `LangOptions`, `TargetInfo`, `ModuleMapFile`, and `clang::Module`.
- Risks/study notes: this subsystem mixes declarative module-map parsing with lazy resolution, shadowing scopes, inferred modules, duplicate header ownership diagnostics, and C++20 modules; correctness depends on many caches staying synchronized with `HeaderSearch`.

## `sources/llvm-project/clang/include/clang/Lex/ModuleMapFile.h`
- Purpose: parsed AST-style representation for module map source files, decoupled from immediate `clang::Module` construction.
- Key symbols: variant-based `modulemap::Decl` and `TopLevelDecl`; node structs such as `RequiresDecl`, `HeaderDecl`, `ModuleDecl`, `ExportDecl`, `ExternModuleDecl`, `ConfigMacrosDecl`, `ConflictDecl`; and aggregate `ModuleMapFile`.
- Core API: `parseModuleMap(...)` returns `std::optional<ModuleMapFile>` from a local `FileID`, discovery directory, and parse context.
- Dependencies/integration: uses `ModuleId`/`ModuleAttributes` from `clang::Module`, `SourceManager`, and diagnostics; `ModuleMap` consumes parsed `ModuleMapFile` objects before or while creating modules.
- Risks/study notes: many fields are reference types (`StringRef`, `SourceLocation`), so lifetime is owned externally by `SourceManager`/buffers; this makes the parsed representation lightweight but context-sensitive.

## `sources/llvm-project/clang/include/clang/Lex/MultipleIncludeOpt.h`
- Purpose: small state machine for recognizing traditional header guards and enabling multiple-include optimization.
- Key state: booleans `ReadAnyTokens`, `ImmediatelyAfterTopLevelIfndef`, `DidMacroExpansion`, plus tracked controlling/defined macros and their source locations.
- Core API/events: `Invalidate`, `ReadToken`, `ExpandedMacro`, `EnterTopLevelIfndef`, `EnterTopLevelConditional`, `ExitTopLevelConditional`, `GetControllingMacroAtEndOfFile`, `GetDefinedMacro`.
- Integration role: designed for `Lexer`/preprocessor event flow; successful detection feeds `HeaderSearch` controlling-macro metadata for skip-on-reinclude optimization.
- Risks/study notes: logic is intentionally conservative; any macro expansion in the guard line or extra top-level tokens invalidates optimization, so understanding caller event ordering is essential.

## `sources/llvm-project/clang/include/clang/Lex/NoTrivialPPDirectiveTracer.h`
- Purpose: PP-callback tracer that records whether the main file has encountered non-trivial preprocessing directives before module declarations, as a workaround around standard wording/module-directive placement rules.
- Key state: `Preprocessor &PP`, `InMainFile`, and `SeenNoTrivialPPDirective`; almost every meaningful callback funnels into `setSeenNoTrivialPPDirective()`.
- Covered events: file changes, embed/inclusion directives, module imports, macro expansion/definition/undefinition, `defined`, and all conditional directive forms; `PragmaDirective` is explicitly ignored here.
- Dependencies/integration: subclasses `PPCallbacks`, so it plugs directly into preprocessor event streams; comments explain the specific motivating case around line-marker-style directives and C++ module directives.
- Risks/study notes: behavior is policy-heavy, not purely syntactic; because this intentionally deviates from strict wording, it is sensitive to future standard changes and corresponding frontend policy updates.
