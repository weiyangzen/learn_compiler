## `sources/llvm-project/clang/lib/Lex/PPMacroExpansion.cpp`
Purpose: core macro-expansion engine for `Preprocessor`. It manages local and module macro history, parses function-like macro arguments, implements builtin macro expansion, and answers feature-query builtins such as `__has_*` and target predicates.

- Important symbols/configuration:
  - Macro history / modules: `getLocalMacroDirectiveHistory`, `appendMacroDirective`, `setLoadedMacroDirective`, `addModuleMacro`, `updateModuleMacroInfo`, `dumpMacroInfo`.
  - Expansion path: `HandleMacroExpandedIdentifier`, `ReadMacroCallArgumentList`, `EnterMacro`, `cacheMacroExpandedTokens`, `removeCachedMacroExpandedTokensOfLastLexer`.
  - Builtins: `RegisterBuiltinMacros`, `ExpandBuiltinMacro`, `ComputeDATE_TIME`, `HasFeature`, `HasExtension`, `EvaluateHasInclude*`, `EvaluateHasEmbed`, `EvaluateFeatureLikeBuiltinMacro`.
  - Config switches heavily used: `LangOptions` (`CPlusPlus`, `MicrosoftExt`, `C23`, `CPlusPlus20`, modules state), `PreprocessorOptions::SourceDateEpoch`, `Diagnostics`, `TargetInfo`, `PPCallbacks`.
- Dependencies:
  - Relies on `MacroInfo`, `MacroDirective`, `ModuleMacro`, `MacroArgs`, `HeaderSearch`, `ModuleMap`, `SourceManager`, `ExternalPreprocessorSource`, `CodeCompletionHandler`, LLVM ADTs.
  - Feature checks are table-driven via `clang/Basic/Features.def`; builtin-template detection pulls `BuiltinTemplates.inc`.
- Integration role:
  - This is the bridge between token lexing and actual macro semantics. It feeds diagnostics/callbacks, resolves module-visible macro ambiguity, and synthesizes tokens/locations for builtin results using `ScratchBuffer` and expansion locations.
  - `__has_include` / `__has_embed` route into header/embed lookup, so this file also influences module/header classification and conditional preprocessing.
- Risks:
  - Macro/module visibility is stateful and generation-based; stale `FullModuleMacroInfo` would misreport active or ambiguous macros.
  - `ReadMacroCallArgumentList` handles many corner cases: elided varargs, code completion, ignored commas, comments, nested parens. Regressions here can silently change preprocessing conformance.
  - `cacheMacroExpandedTokens` must repair `TokenLexer::Tokens` pointers after vector growth; pointer invalidation bugs would corrupt nested expansion state.
  - Builtins with filesystem/time dependence (`__DATE__`, `__TIME__`, `__TIMESTAMP__`, `__has_include`, `__has_embed`) affect reproducibility and are guarded partly by `SourceDateEpoch`.
- Study notes:
  - Follow `HandleIdentifier` in `Preprocessor.cpp` into `HandleMacroExpandedIdentifier` for the main expansion path.
  - The “fast path” is explicit: empty macro, single-token trivial expansion, otherwise `EnterMacro`.
  - The module-macro ambiguity logic is more about override graphs plus visibility than simple “latest definition wins”.

## `sources/llvm-project/clang/lib/Lex/Pragma.cpp`
Purpose: pragma dispatch/registration layer plus implementations of many builtin pragma handlers, including `_Pragma` / `__pragma` expansion support, diagnostic pragmas, module pragmas, macro stack pragmas, and various Clang/MSVC/GCC extensions.

- Important symbols/configuration:
  - Registry/dispatch: `PragmaHandler`, `PragmaNamespace`, `Preprocessor::HandlePragmaDirective`, `AddPragmaHandler`, `RemovePragmaHandler`, `RegisterBuiltinPragmas`, `IgnorePragmas`.
  - Inline pragma operators: `Handle_Pragma`, `prepare_PragmaString`, `HandleMicrosoft__pragma`, backed by `TokenCollector`.
  - High-impact handlers: `HandlePragmaOnce`, `HandlePragmaPoison`, `HandlePragmaSystemHeader`, `HandlePragmaDependency`, `HandlePragmaPushMacro`, `HandlePragmaPopMacro`, `HandlePragmaIncludeAlias`, `HandlePragmaModuleBuild`, `HandlePragmaHdrstop`.
  - Config gating: `LangOpts.MicrosoftExt`, `PragmasEnabled`, `PreprocessorOptions::DisablePragmaDebugCrash`, PCH / hdrstop state, module language options.
- Dependencies:
  - Uses `HeaderSearch`, `ModuleLoader`, `ModuleMap`, `PPCallbacks`, `Diagnostics`, `SourceManager`, `Lexer`, `LiteralSupport`, `MacroInfo`, and token utilities.
  - Plugin integration is via `PragmaHandlerRegistry`.
- Integration role:
  - Central hook point from `#pragma`, `_Pragma`, and `__pragma` into preprocessor state mutation.
  - Affects include semantics (`once`, `include_alias`, `dependency`), diagnostics mappings (`diagnostic`, `warning`), module visibility/build state, macro definition state (`push_macro`/`pop_macro`), and source classification (`system_header`).
  - `_Pragma` handling is careful to validate early during macro-arg pre-expansion but defer execution by reinjecting tokens.
- Risks:
  - Several handlers mutate global preprocessor state; malformed recovery must avoid leaving the lexer in inconsistent directive mode.
  - `push_macro` / `pop_macro` reuses `MacroInfo*` snapshots and appends undef/def directives; misuse can affect unused-macro warnings and macro-history ordering.
  - Module build scanning in `HandlePragmaModuleBuild` raw-lexes the underlying buffer and manually tracks nesting; directive-shape assumptions here are brittle.
  - Debug pragmas intentionally expose crash/assert/trap paths; safe only under explicit opt-in controls.
- Study notes:
  - `RegisterBuiltinPragmas` is the canonical inventory of supported pragmas and namespaces.
  - `_Pragma` and `__pragma` are worth reading first; they explain how pragma text becomes a synthetic lexer/token stream.
  - Many handlers only parse and notify callbacks; some actually alter `HeaderInfo`, diagnostics mappings, or submodule state.

## `sources/llvm-project/clang/lib/Lex/PreprocessingRecord.cpp`
Purpose: stores a queryable record of preprocessing events for later consumers, including includes, macro definitions/expansions/references, and skipped conditional ranges.

- Important symbols/configuration:
  - Core storage/query: `PreprocessingRecord`, `getPreprocessedEntitiesInRange`, `getPreprocessedEntitiesInRangeSlow`, `findLocalPreprocessedEntitiesInRange`, `addPreprocessedEntity`, `getPreprocessedEntity`.
  - External-source support: `SetExternalSource`, `allocateLoadedEntities`, `getLoadedPreprocessedEntity`, `allocateSkippedRanges`, `ensureSkippedRangesLoaded`.
  - Event recording: `MacroDefined`, `MacroUndefined`, `MacroExpands`, `Ifdef`/`Ifndef`/`Defined` variants, `InclusionDirective`, `SourceRangeSkipped`.
  - Entity types visible here: `InclusionDirective`, `MacroDefinitionRecord`, `MacroExpansion`, generic `PreprocessedEntity`.
- Dependencies:
  - Driven by `PPCallbacks`-style events from the preprocessor.
  - Depends on `SourceManager` ordering, `MacroInfo`, `Token`, `IdentifierInfo`, and optional external deserialization source.
- Integration role:
  - Acts as the preprocessor-side event log consumed by later tooling/AST consumers.
  - Tracks both local entities and lazily-loaded external entities, using negative IDs for loaded entities and positive IDs for local ones.
  - Maintains `MacroDefinitions` so macro expansions can point back to definition records instead of just names.
- Risks:
  - Entity ordering is not always append-only; macro-expanded include names and reordered macro-argument expansions require insertion into the middle of `PreprocessedEntities`.
  - `findBeginLocalPreprocessedEntity` intentionally uses a manual search because end locations may be unordered; this is a sign that naive range assumptions are unsafe.
  - External entities may require partial deserialization just to answer file/range membership unless the source provides a shortcut.
- Study notes:
  - This file is about bookkeeping, not expansion logic.
  - Read `addPreprocessedEntity` carefully: it documents the non-monotonic ordering cases Clang must preserve.
  - `InclusionDirective` stores a copied filename string in allocator-owned memory, so entity lifetime is tied to the record arena.

## `sources/llvm-project/clang/lib/Lex/Preprocessor.cpp`
Purpose: primary `Preprocessor` construction, initialization, token lexing front door, code-completion plumbing, module contextual-keyword handling, scratch-token creation, safe-buffer opt-out tracking, and preprocessing-record setup.

- Important symbols/configuration:
  - Lifecycle: constructor, destructor, `Initialize`, `InitializeForModelFile`, `FinalizeForModelFile`, `EnterMainSourceFile`, `EndSourceFile`.
  - Lexing front door: `HandleIdentifier`, `Lex`, `LexTokensUntilEOF`, `LexHeaderName`, `peekNextPPToken`, `LookUpIdentifierInfo`.
  - Module/C++20 logic: `HandleModuleContextualKeyword`, `HandleModuleName`, `LexModuleNameContinue`, `CollectPPImportSuffix`, `EnterModuleSuffixTokenStream`, `makeModuleVisible`.
  - Utility/state: `CreateString`, `SplitToken`, `FinishLexStringLiteral`, `parseSimpleIntegerLiteral`, `createPreprocessingRecord`, safe-buffer opt-out APIs, checkpointing, stats/memory reporting.
  - Constructor config touches many flags: comment retention, macro expansion enablement, pragma enablement, incremental processing, PCH-through-header / `hdrstop`, preamble recording, max tokens.
- Dependencies:
  - Central dependency hub: `HeaderSearch`, `SourceManager`, `ModuleLoader`, `ExternalPreprocessorSource`, `ScratchBuffer`, `Pragma` system, `MacroInfo`/`MacroArgs`, `PreprocessingRecord`, code completion.
- Integration role:
  - This is the coordinator joining lexers, macro expansion, pragmas, modules, callbacks, scratch storage, diagnostics, and external sources.
  - `HandleIdentifier` is the key decision point: update stale identifiers, diagnose poisoning, expand macros, warn on future keywords/extensions, and detect C++20 `import`/`module` directives.
  - `EnterMainSourceFile` wires together main file, predefines buffer, PCH-through-header, `hdrstop`, and no-trivial-directive tracing.
- Risks:
  - Lexing is reentrant; `LexLevel`, deferred lexer destruction, reinjected tokens, and callback timing are all delicate.
  - Module contextual-keyword recognition depends on physical line starts and lookahead token shape; mistakes here change whether tokens are treated as directives or ordinary identifiers.
  - `SetCodeCompletionPoint` rewrites file contents by inserting a NUL byte, so offsets and preamble interactions must stay exact.
  - Safe-buffer opt-out regions are tracked separately for local and loaded sources; serialization/deserialization mismatches would misclassify warnings.
- Study notes:
  - Start with constructor + `Initialize`, then `HandleIdentifier`, then `Lex`; that gives the control-flow skeleton.
  - `CreateString` and `ScratchBuffer` are foundational for synthetic tokens produced all over the lexer/preprocessor stack.
  - `NoTrivialPPDirectiveTracer` is specifically for module diagnostics quality, not general tracing.

## `sources/llvm-project/clang/lib/Lex/PreprocessorLexer.cpp`
Purpose: small adapter layer for file-backed preprocessor lexers, mainly handling include-filename lexing mode and file lookup.

- Important symbols/configuration:
  - `PreprocessorLexer::PreprocessorLexer` captures `InitialNumSLocEntries`.
  - `LexIncludeFilename` toggles `ParsingFilename` around a lex operation and dispatches either raw lexing or full preprocessing based on `LexingRawMode`.
  - `getFileEntry` maps `FileID` back through `SourceManager`.
- Dependencies:
  - Depends directly on `Preprocessor`, `SourceManager`, and token types.
- Integration role:
  - Supports include/header-name parsing from file lexers, especially where header-name tokenization rules differ from normal preprocessing tokenization.
  - `ParsingFilename` is a guard used by higher-level logic to avoid recursive filename parsing during constructs like nested `__has_include`.
- Risks:
  - Reentrancy is explicitly guarded with `assert(ParsingFilename == false)`.
  - Choosing `IndirectLex` vs `PP->Lex` affects whether macro expansion happens during filename parsing; bugs here would break include semantics or conditional builtin checks.
- Study notes:
  - Minimal file, but important because `LexHeaderName` in `Preprocessor.cpp` relies on this mode switch.
  - `InitialNumSLocEntries` suggests some consumers care about source-location growth across the lexer lifetime, though this file itself does not use it further.

## `sources/llvm-project/clang/lib/Lex/ScratchBuffer.cpp`
Purpose: allocator for synthetic token text stored in temporary memory buffers and given stable `SourceLocation`s.

- Important symbols/configuration:
  - `ScratchBufSize` fixed at 4060 bytes per default chunk.
  - `ScratchBuffer::getToken` inserts a leading newline, copies token bytes, NUL-terminates them, and returns a location inside the scratch file buffer.
  - `AllocScratchBuffer` allocates a new writable memory buffer, registers it as a `FileID`, and zero-initializes it for deterministic PCH dumping.
- Dependencies:
  - Uses `SourceManager` and LLVM `WritableMemoryBuffer`.
- Integration role:
  - Backing store for synthetic spellings emitted by the preprocessor, such as builtin macro expansions and synthesized header-name/module tokens.
  - The leading newline and separate NUL-terminated storage make relexing and diagnostics behave like each scratch token lives on its own virtual line.
- Risks:
  - Reusing the current scratch buffer invalidates cached line-offset data, so `getToken` clears `SourceLineCache`; stale cache use would corrupt diagnostics/line mapping.
  - Large requests bypass the default chunk size; callers relying on locality or chunk count should not assume fixed-size pages.
- Study notes:
  - This file is simple but critical: many synthetic-token locations throughout `Preprocessor.cpp` and `PPMacroExpansion.cpp` ultimately come from here.
  - The design optimizes for stable source locations and readable diagnostics more than raw allocation efficiency.
