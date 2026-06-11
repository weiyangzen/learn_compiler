## `sources/llvm-project/clang/include/clang/Lex/PPCallbacks.h`

- **Purpose:** Defines the main observer interface for Clang preprocessor activity. `PPCallbacks` is the extension point for include handling, macro lifecycle, conditional directives, pragmas, module imports, and `#embed`/`__has_*` queries; `Preprocessor::addPPCallbacks()` chains instances through `PPChainedCallbacks`.
- **Important symbols / deps:** Rich callback surface includes `FileChanged`, `InclusionDirective`, `MacroDefined`, `SourceRangeSkipped`, `If`/`Elif`/`Else`/`Endif`, module callbacks, pragma callbacks, and newer embed-related hooks using `LexEmbedParametersResult`. Depends on `SourceLocation`, `SourceManager`, `IdentifierInfo`, `MacroDefinition`, `ModuleLoader`, `PragmaIntroducerKind`, and LLVM containers/function refs.
- **Integration / risks / study notes:** `PPChainedCallbacks` forwards nearly every event to both children and ORs skip decisions for missing include/embed files, so ordering matters for side effects. Lifetime management is notable: `releasePreservedDescendants` and `releaseIfPreserved` let callers detach owned callback subtrees safely. `HasInclude` and some destructors are only declared here, so behavior details live elsewhere.

## `sources/llvm-project/clang/include/clang/Lex/PPConditionalDirectiveRecord.h`

- **Purpose:** Specialized `PPCallbacks` implementation that records conditional-preprocessing regions and answers source-location queries against them.
- **Important symbols / deps:** Stores active nesting in `CondDirectiveStack` and flattened source-ordered records in `CondDirectiveLocs`; `CondDirectiveLoc::Comp` uses `SourceManager::isBeforeInTranslationUnit` for ordering. Public queries are `rangeIntersectsConditionalDirective`, `areInDifferentConditionalDirectiveRegion`, and `findConditionalDirectiveRegionLoc`.
- **Integration / risks / study notes:** It overrides only conditional callbacks (`If*`, `Elif*`, `Else`, `Endif`), so it is intended to be registered as a passive recorder beside normal preprocessing. Correctness depends on source-order comparisons across file/macro locations; that makes `SourceManager` semantics central. Implementation details for region creation and query algorithms are not visible here.

## `sources/llvm-project/clang/include/clang/Lex/PPDirectiveParameter.h`

- **Purpose:** Minimal base type for parsed preprocessor directive parameters such as `#embed` options.
- **Important symbols / deps:** Sole state is `SourceRange R`; `getParameterRange()` exposes the original source span. Depends only on `clang/Basic/SourceLocation.h`.
- **Integration / risks / study notes:** This is intentionally tiny and value-like, meant to be embedded in richer parameter structs rather than used polymorphically. There is no virtual destructor or RTTI hook, so it is a structural base, not an owning interface.

## `sources/llvm-project/clang/include/clang/Lex/PPEmbedParameters.h`

- **Purpose:** Models parsed `#embed` parameters after lexing, separating standardized parameters (`limit`, `prefix`, `suffix`, `if_empty`) from Clang extension `clang::offset`.
- **Important symbols / deps:** Each parameter type subclasses `PPDirectiveParameter` and stores either numeric payload (`Offset`, `Limit`) or token sequences (`SmallVector<Token, 2>`). `LexEmbedParametersResult` aggregates optionals for each recognized parameter plus `UnrecognizedParams`, with helpers `PrefixTokenCount()` and `SuffixTokenCount()`.
- **Integration / risks / study notes:** `Preprocessor::LexEmbedParameters` and embed-related callbacks consume this structure, so it is the ABI between low-level parsing and directive handling. Token-sequence parameters preserve raw preprocessing tokens rather than semantic values, which is important for replay/emission but pushes interpretation complexity downstream. Multiple parameters are represented independently; validation of duplicates/conflicts is not visible here.

## `sources/llvm-project/clang/include/clang/Lex/Pragma.h`

- **Purpose:** Declares the registration and dispatch framework for pragma handling.
- **Important symbols / deps:** `PragmaIntroducerKind`/`PragmaIntroducer` encode whether a pragma came from `#pragma`, `_Pragma`, or `__pragma`. `PragmaHandler` is the abstract handler interface; `EmptyPragmaHandler` ignores pragmas; `PragmaNamespace` provides hierarchical dispatch via `llvm::StringMap<std::unique_ptr<PragmaHandler>>`; `prepare_PragmaString` destringizes `_Pragma` input per C11 rules.
- **Integration / risks / study notes:** `Preprocessor` owns a top-level `PragmaNamespace` and installs/removes handlers dynamically, including plugin handlers. Ownership is transferred into `PragmaNamespace`, so handler lifetime is managed by registration. Exact matching/fallback behavior depends on `FindHandler` and null-name handlers, which are declared here but implemented elsewhere.

## `sources/llvm-project/clang/include/clang/Lex/PreprocessingRecord.h`

- **Purpose:** Defines the persistent record of preprocessing events used by tooling, AST serialization, and detailed macro/include history tracking.
- **Important symbols / deps:** Core hierarchy is `PreprocessedEntity` with concrete `MacroDefinitionRecord`, `MacroExpansion`, and `InclusionDirective`; allocation is forced through `PreprocessingRecord`’s `llvm::BumpPtrAllocator` via custom `operator new`. `ExternalPreprocessingRecordSource` supports lazy loading of entities and skipped ranges from serialized sources.
- **Integration / risks / study notes:** `PreprocessingRecord` itself is a `PPCallbacks` sink, so `Preprocessor::createPreprocessingRecord()` wires it directly into the event stream. The iterator design is unusual: loaded external entities are indexed with negative positions to preserve source order across chained sources. Study the caching (`CachedRangeQuery`), macro-definition map, and loaded/local ID scheme carefully, because they are central to performance and serialization correctness.

## `sources/llvm-project/clang/include/clang/Lex/Preprocessor.h`

- **Purpose:** Main public interface and state container for Clang preprocessing: token lexing, macro expansion, include/module handling, pragma dispatch, conditional evaluation, PCH/preamble replay, code completion hooks, and preprocessing statistics.
- **Important symbols / deps:** Large dependency surface includes diagnostics, language/target options, `HeaderSearch`, `Lexer`, `TokenLexer`, `MacroInfo`, `ModuleLoader`, `PPCallbacks`, `PreprocessingRecord`, and `PPEmbedParameters`. Key internal structures include `MacroState`/`MacroMap` for macro history plus module visibility, `IncludeMacroStack` for file/macro nesting, token caching/backtracking machinery, `PreambleConditionalStackStore`, module-state machines (`StdCXXImportSeq`, `TrackGMF`, `ModuleDeclSeq`), and annotation/unsafe-buffer region tracking.
- **Integration role:** This header is the hub that ties lexer output to the rest of the frontend. It owns builtin identifiers, registered pragmas/comment handlers, the active callback chain, optional preprocessing recorder, header inclusion state, and external sources. Methods like `Lex`, `EnterSourceFile`, `EnterMacro`, `HandleDirective`, `HandleIdentifier`, `LookupFile`, `HandleIncludeDirective`, and `EvaluateDirectiveExpression` are the visible coordination points.
- **Risks / study notes:** Complexity and mutable global-ish state are the main risk: macro expansion flags, backtracking caches, lexer-stack transitions, module visibility, and preamble replay all interact. Many invariants are encoded only by booleans and comments (`LexLevel`, `DisableMacroExpansion`, `ParsingIfOrElifDirective`, `SkippingExcludedConditionalBlock`), so implementation review should focus on reentrancy and state restoration paths. Newer features visible here include `#embed`, C++20 module/import tracking, safe-buffer opt-out regions, and standard library version probing.

## `sources/llvm-project/clang/include/clang/Lex/PreprocessorLexer.h`

- **Purpose:** Abstract base for lexers that feed the preprocessor from a file-like source while preserving preprocessor-specific state.
- **Important symbols / deps:** Stores `Preprocessor *PP`, owning `FileID`, raw-mode/directive/filename flags, `MultipleIncludeOpt MIOpt`, and a `SmallVector<PPConditionalInfo>` conditional stack. Core virtual hooks are `IndirectLex(Token&)` and `getSourceLocation()`.
- **Integration / risks / study notes:** `Preprocessor` treats this as the current file-side lexer abstraction, distinct from `TokenLexer` for macro streams. Conditional stack helpers (`pushConditionalLevel`, `popConditionalLevel`, `peekConditionalLevel`) are the shared storage that preamble recording/replay relies on. Raw mode semantics are important: no macro expansion, no callback traffic, no diagnostics, and no include-stack popping.

## `sources/llvm-project/clang/include/clang/Lex/PreprocessorOptions.h`

- **Purpose:** Configuration object for initializing preprocessor behavior, especially command-line macro/includes, PCH/preamble settings, remapped files, and special parsing modes.
- **Important symbols / deps:** Contains vectors for `Macros`, `Includes`, `MacroIncludes`, `ChainedIncludes`, remapped files/buffers, and `EmbedEntries`; booleans control `UsePredefines`, `DetailedRecord`, `GeneratePreamble`, `SingleFileParseMode`, `SingleModuleParseMode`, `RetainExcludedConditionalBlocks`, and more. `DisableValidationForModuleKind` is a bitmask enum used for PCH/module validation policy.
- **Integration / risks / study notes:** `Preprocessor` reads these options to decide major execution modes, so this file is effectively part of frontend configuration ABI. `resetNonModularOptions()` is a useful boundary marker for what must not affect module builds. Some options are subtle and performance-sensitive, especially remapped buffers retention, detailed record generation, and single-file/module parse modes.

## `sources/llvm-project/clang/include/clang/Lex/ScratchBuffer.h`

- **Purpose:** Provides temporary source-backed storage for synthesized token text such as builtin macro expansions and pasted tokens.
- **Important symbols / deps:** Maintains a current scratch allocation (`CurBuffer`, `BytesUsed`) plus `BufferStartLoc` in the `SourceManager`. Public API is `getToken(const char *Buf, unsigned Len, const char *&DestPtr)`, with internal growth via `AllocScratchBuffer`.
- **Integration / risks / study notes:** `Preprocessor::CreateString` and related token-synthesis paths depend on this to hand back `SourceLocation`s that behave like normal source-backed tokens. Correct location accounting matters because diagnostics and later lexing rely on these synthetic buffers being represented consistently.

## `sources/llvm-project/clang/include/clang/Lex/Token.h`

- **Purpose:** Defines Clang’s preprocessing/parser token object, including ordinary tokens, literals, raw identifiers, EOF payloads, and parser-produced annotation tokens.
- **Important symbols / deps:** Storage is compact but overloaded: `Loc`, `UintData`, `PtrData`, `Kind`, and bitfield-style `Flags`. Important APIs include kind predicates, location/range accessors, `getIdentifierInfo` / `getLiteralData` / `getAnnotationValue`, and flag helpers for macro-expansion behavior, whitespace, reinjection, UCNs, placeholder tokens, and “seen no-trivial PP directive”.
- **Integration / risks / study notes:** This is a foundational ABI type used across lexer, preprocessor, parser, and serialization code, so flag semantics matter a lot. Annotation tokens reuse the length slot as end location, which is efficient but easy to misuse. The file also defines `PPConditionalInfo` and `PragmaLoopHintInfo`, so it carries small but important protocol structs beyond plain token representation.

## `sources/llvm-project/clang/include/clang/Lex/TokenConcatenation.h`

- **Purpose:** Encapsulates the “do these adjacent tokens require whitespace?” decision used when re-emitting tokens without changing meaning.
- **Important symbols / deps:** `TokenConcatenation` stores a reference to `Preprocessor` and a per-token-kind `TokenInfo` table with `AvoidConcatInfo` classification (`aci_never_avoid_concat`, `aci_custom_firstchar`, `aci_custom`, `aci_avoid_equal`). Public API is `AvoidConcat(const Token &PrevPrevTok, const Token &PrevTok, const Token &Tok)`.
- **Integration / risks / study notes:** This is a small interface over logic that is usually performance-sensitive in pretty-printing / preprocessed output generation. The presence of `PrevPrevTok` suggests context-sensitive cases beyond simple pairwise concatenation. Real behavior lives in the implementation file; this header mainly exposes the policy shape.

## `sources/llvm-project/clang/include/clang/Lex/TokenLexer.h`

- **Purpose:** Lexer over token buffers rather than character buffers, used for macro expansion, reinjected token streams, and pragma-generated token sequences.
- **Important symbols / deps:** Tracks the macro being expanded, actual macro arguments, source locations for expansion bookkeeping, token ownership, reinjection flag, and whether further macro expansion is disabled. Key operations are `Init(...)`, `Lex(Token&)`, `peekNextPPToken()`, `ExpandFunctionArguments()`, token pasting via `pasteTokens`, and variadic-macro helpers such as `MaybeRemoveCommaBeforeVaArgs`.
- **Integration / risks / study notes:** `Preprocessor` swaps between `PreprocessorLexer` and `TokenLexer` on its active stack, so source-location fidelity here is critical. The header shows explicit support for Microsoft comment-paste behavior, `__VA_OPT__` stringification/charification, and macro-argument source remapping. Bugs in ownership or cached-token coordination would likely surface as hard-to-debug expansion/relex issues.

## `sources/llvm-project/clang/include/clang/Lex/VariadicMacroSupport.h`

- **Purpose:** Small support layer for defining and expanding ISO variadic macros, especially `__VA_ARGS__` and `__VA_OPT__`.
- **Important symbols / deps:** `VariadicMacroScopeGuard` temporarily unpoisons `__VA_ARGS__` / `__VA_OPT__` during macro-definition lexing and repoisons them on exit. `VAOptDefinitionContext` tracks nesting of parentheses within a `__VA_OPT__`; `VAOptExpansionContext` extends it with expansion-time metadata such as the current `__VA_OPT__` location, token index before the expansion, stringify/charify state, and placeholder-edge flags.
- **Integration / risks / study notes:** This header exists to isolate tricky state-machine logic from the main preprocessor/macro-expansion code. Correct reset and nesting behavior are essential because `__VA_OPT__` interacts with token pasting and stringification rules. The classes are tightly coupled to `Preprocessor` internals through cached builtin identifiers.

## `sources/llvm-project/clang/include/clang/Options/CMakeLists.txt`

- **Purpose:** Build rule for generating Clang driver option parser definitions from TableGen input.
- **Important symbols / deps:** Sets `LLVM_TARGET_DEFINITIONS` to `Options.td`, runs `tablegen(LLVM Options.inc -gen-opt-parser-defs)`, and exposes the result via `add_public_tablegen_target(ClangDriverOptions)`.
- **Integration / risks / study notes:** This is ABI/tooling-relevant build metadata: option parsing code is generated, not hand-written. Any consumer studying command-line options needs to follow the `Options.td`/generated `Options.inc` path rather than expecting normal C++ source here.

## `sources/llvm-project/clang/include/clang/Options/ClangOptionDocs.td`

- **Purpose:** TableGen source for generated Clang command-line option documentation.
- **Important symbols / deps:** `GlobalDocumentation` defines the intro text, `Program = "Clang"`, visibility filtering via `VisibilityMask = ["DefaultVis"]`, and ignored flag categories. It includes `Options.td` under `#define GENERATING_DOCS`, so the same option records drive both parser generation and docs generation.
- **Integration / risks / study notes:** This is documentation-generation configuration, not runtime parser logic, but it is tightly coupled to the options schema. The explicit warning in `Intro` shows the final docs are generated artifacts; edits belong here or in `Options.td`, not in rendered documentation.
