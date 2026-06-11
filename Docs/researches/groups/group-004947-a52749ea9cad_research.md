## `sources/llvm-project/clang/lib/Lex/MacroArgs.cpp`
Purpose: implements `MacroArgs`, the preprocessor-side container for actual macro invocation arguments, including unexpanded token storage, cached pre-expanded arguments, and `#` / `#@` stringification.

Important symbols and behavior:
- `MacroArgs::create` reuses nodes from `Preprocessor::MacroArgCache` when possible, otherwise allocates trailing `Token` storage with `safe_malloc` and placement `new`.
- `destroy` does not free memory; it clears cached expansion vectors and returns the object to the preprocessor freelist.
- `deallocate` is the real destructor/free path used by `Preprocessor` freelist management.
- `getUnexpArgument` walks EOF-delimited trailing token storage to locate the Nth argument.
- `ArgNeedsPreexpansion` is intentionally conservative: any identifier with a macro definition forces pre-expansion.
- `getPreExpArgument` temporarily enters macro-argument pre-expansion mode, pushes a fake token stream with `EnterTokenStream`, lexes until EOF, then manually unwinds lexer/caching state.
- `StringifyArgument` implements C99 macro stringification rules, including whitespace normalization, literal escaping, invalid trailing backslash diagnosis, and MSVC charize handling.

Dependencies:
- Tight coupling with `Preprocessor` lexer stack/caching state and diagnostics.
- Uses `MacroInfo` for parameter count / variadic checks.
- Relies on `Token` being trivially copyable/destructible for trailing-storage and `free(this)` lifetime rules.

Integration role:
- Central glue between macro invocation parsing and macro replacement expansion.
- Feeds both ordinary macro substitution and special operators like `#` and `#@`.

Risks:
- Manual memory/lifetime handling is fragile; correctness depends on trivial `Token` semantics and balanced lexer-stack cleanup.
- `getPreExpArgument` mutates global preprocessor state; bugs here can leak caching/lexer-stack corruption across later lexing.
- EOF-delimited argument layout means malformed storage or bad bounds logic would misparse subsequent arguments.

Study notes:
- Trace `create`/`destroy`/`deallocate` together; this is a cache-reuse design, not RAII ownership.
- For macro semantics, study `StringifyArgument` and `getPreExpArgument` first; they encode the nontrivial language rules.

## `sources/llvm-project/clang/lib/Lex/MacroInfo.cpp`
Purpose: implements macro-definition metadata and directive-chain logic: macro structural equality, dump support, directive lookup across redefine/undef/visibility history, and module macro allocation.

Important symbols and behavior:
- `MacroInfo::MacroInfo` initializes definition flags such as function-like, varargs kinds, builtin status, disable/use state, and warning policies.
- `getDefinitionLengthSlow` computes byte length of replacement text from first/last token expansion locations via `SourceManager`.
- `isIdenticalTo` compares macro definitions either lexically or syntactically:
  - lexical mode requires identical parameter names and token spacing flags.
  - syntactic mode permits different parameter identifiers if they occupy equivalent parameter positions.
- `dump` prints macro flags, parameter names, and replacement tokens while preserving semantically meaningful leading space.
- `MacroDirective::getDefinition` walks a previous-directive chain to find the active definition plus nearest `#undef` and visibility state.
- `findDirectiveAtLoc` answers “which definition applied at location L?” with translation-unit ordering.
- `ModuleMacro::create` uses the preprocessor allocator plus tail allocation for override pointers.

Dependencies:
- `SourceManager` for source-order and definition-length calculations.
- `Preprocessor::getSpelling` for token spelling comparison.
- LLVM RTTI helpers (`dyn_cast`, `isa`, `cast`) for directive subtype dispatch.

Integration role:
- `MacroInfo` is the stable semantic record behind `#define`.
- `MacroDirective` models macro history over time, which matters for module import state, visibility, and location-sensitive lookup.
- `ModuleMacro` connects macros to Clang modules and override relationships.

Risks:
- `isIdenticalTo` mixes semantic and lexical comparison details; whitespace/start-of-line flags are easy to overlook but language-relevant.
- Directive history resolution is location-sensitive and depends on correct previous-chain ordering.
- `getDefinitionLengthSlow` assumes both ends of the macro definition live in one `FileID`.

Study notes:
- Separate three concepts while reading: current macro body (`MacroInfo`), historical chain (`MacroDirective`), and module ownership (`ModuleMacro`).
- The size static assert shows this type is layout-sensitive and optimized.

## `sources/llvm-project/clang/lib/Lex/ModuleMap.cpp`
Purpose: core implementation of Clang’s module map system: parsing results are turned into `Module` objects, headers are resolved and classified, inferred modules/frameworks are created, and include/module-use diagnostics are enforced.

Important symbols and behavior:
- Header-role conversion helpers: `headerRoleToKind`, `headerKindToRole`, `isModular`.
- Module reference resolution: `resolveModuleId`, `resolveExport`, `resolveUses`, `resolveConflicts`.
- Header lookup/resolution:
  - `findHeader` searches absolute paths, normal module-relative paths, and framework `Headers` / `PrivateHeaders`.
  - `resolveHeader` records umbrella headers or adds resolved headers; missing required headers can mark a module unavailable.
  - `resolveAsBuiltinHeader` maps eligible system headers to Clang builtin headers.
  - lazy stat-based deferral via `addUnresolvedHeader`, `LazyHeadersBySize`, `LazyHeadersByModTime`, and `resolveHeaderDirectives`.
- Ownership and diagnostics:
  - `findKnownHeader`, `findModuleForHeader`, `findAllModulesForHeader`.
  - `diagnoseHeaderInclusion` enforces private-header access, `use` declarations, and non-modular include warnings/errors.
  - `diagnoseDuplicateHeaderOwnership` reports competing explicit/umbrella owners across top-level modules.
- Module creation/inference:
  - ordinary creation via `findOrCreateModule`, `createModule`.
  - C++20 module-unit variants: global/private fragments, interface unit, implementation unit, header unit.
  - inferred umbrella-driven submodules in `findOrCreateModuleForHeaderInUmbrellaDir`.
  - inferred framework modules in `inferFrameworkModule`, including automatic umbrella/header discovery and default link inference.
- Module map parsing/load pipeline:
  - `parseModuleMapFile` stores parsed ASTs and collects extern module references.
  - `findOrLoadModule` lazily materializes a named parsed module through `ModuleMapLoader`.
  - second `parseAndLoadModuleMapFile` parses and immediately loads.
- `ModuleMapLoader` applies parsed AST nodes to `ModuleMap`, handling module declarations, `requires`, headers, umbrella dirs, exports, `export_as`, `use`, `link`, config macros, conflicts, inferred-module syntax, and private-module naming diagnostics.

Dependencies:
- Heavy use of `SourceManager`, `FileManager`, `HeaderSearch`, `DiagnosticsEngine`, `LangOptions`, `TargetInfo`, VFS/path utilities, and parsed AST nodes from `modulemap::parseModuleMap`.
- Depends on `Module` APIs for availability, exports, uses, umbrella state, submodule lookup, and build-mode checks.

Integration role:
- This is the preprocessor/module boundary manager: it maps filesystem/modulemap declarations into semantic modules and mediates include-to-module ownership.
- Also bridges Clang modules and C++20 module-unit bookkeeping visible in this file.

Risks:
- Very stateful: correctness depends on consistent updates to `Headers`, `UmbrellaDirs`, `ParsedModules`, lazy-header maps, and module availability flags.
- Inference behavior is path- and filesystem-sensitive; canonicalization/symlink hacks are intentional but subtle.
- Diagnostics and ownership resolution can change based on availability, privacy, textual/excluded roles, and top-level-vs-private module conventions.
- Loader redefinition skipping has many special cases (`AST`, inferred, framework, main-input reload, same-location), so regression risk is high around duplicate module definitions.

Study notes:
- Read in layers: header resolution, module creation/inference, diagnostics, then loader.
- The `ModuleMapLoader` methods are the best map from parsed syntax to semantic effects.
- Pay attention to “lazy resolution” paths; the module map may not eagerly stat or resolve every header.

## `sources/llvm-project/clang/lib/Lex/ModuleMapFile.cpp`
Purpose: parses module map source text into a lightweight AST (`ModuleMapFile` and nested decl structs) used later by `ModuleMap.cpp`.

Important symbols and behavior:
- `MMToken` is a custom reduced token type for module map grammar; it stores token kind, raw source location, and either string slice or integer value.
- `modulemap::parseModuleMap` sets up a raw `Lexer` in C99 mode, optionally starting at `Offset`, then drives `ModuleMapFileParser`.
- `ModuleMapFileParser` methods implement the grammar:
  - top level: `parseTopLevelDecls`
  - modules / submodules: `parseModuleDecl`
  - extern module maps: `parseExternModuleDecl`
  - members: `parseConfigMacrosDecl`, `parseConflictDecl`, `parseExportDecl`, `parseExportAsDecl`, `parseUseDecl`, `parseRequiresDecl`, `parseHeaderDecl`, `parseExcludeDecl`, `parseUmbrellaDirDecl`, `parseLinkDecl`
  - helpers: `consumeToken`, `skipUntil`, `parseModuleId`, `parseOptionalAttributes`
- `consumeToken` lexes raw tokens and translates keywords manually; it ignores comments, rejects string UDLs, parses numeric literals as plain integers, and treats `#pragma clang module contents` as end-of-file.
- `parseHeaderDecl` also parses inline `{ size ... mtime ... }` attributes for lazy file resolution.
- `parseOptionalAttributes` recognizes `[system]`, `[extern_c]`, `[exhaustive]`, and `[no_undeclared_includes]`; unknown attributes warn but still parse through.
- Dump support at bottom prints a simplified AST view.

Dependencies:
- Uses Clang raw lexer/token kinds, `SourceManager`, `DiagnosticsEngine`, and AST node types from `clang/Lex/ModuleMapFile.h`.
- Feeds directly into `ModuleMapLoader` in `ModuleMap.cpp`.

Integration role:
- Syntax front-end for module maps; it intentionally stops at a simple AST and leaves semantic validation/materialization to `ModuleMap`.
- `Offset` support enables incremental/partial parsing flows.

Risks:
- This parser is deliberately permissive in some places and recovery-oriented in others; downstream code must tolerate partial ASTs after diagnostics.
- `consumeToken`’s special handling of `#pragma clang module contents` is easy to miss but affects parse termination.
- String literal handling strips surrounding quotes by pointer arithmetic; correctness depends on raw lexer token invariants.

Study notes:
- Best file for understanding module map grammar accepted by Clang.
- Compare parser productions here with `ModuleMapLoader` handlers to see where syntax validation stops and semantic validation begins.

## `sources/llvm-project/clang/lib/Lex/PPCaching.cpp`
Purpose: implements token caching/backtracking support inside `Preprocessor`, used for lookahead and reparsing without re-entering the underlying lexer stack incorrectly.

Important symbols and behavior:
- `LastBacktrackPos` decodes stored backtrack positions; negative encoding (`~pos`) marks “unannotated” mode.
- `EnableBacktrackAtThisPos` records current cached position, optionally snapshots unannotated token state, and enters caching mode.
- `CommitBacktrackedTokens` cancels the most recent backtrack frame without rewinding.
- `Backtrack` rewinds `CachedLexPos`, optionally restores unannotated token cache, and recomputes current lexer kind.
- `CachingLex` serves tokens from `CachedTokens` when possible; otherwise it exits caching mode, lexes normally, and re-caches if backtracking is active.
- `PeekAhead` force-fills cache up to `N` tokens ahead.
- `AnnotatePreviousCachedTokens` collapses a token sequence already cached into one annotation token, with a safety assert that no backtrack position points into the replaced range.
- `ReplacePreviousCachedToken` swaps the last cached token for a provided token sequence.

Dependencies:
- Relies on `Preprocessor` internal fields: `CachedTokens`, `CachedLexPos`, `BacktrackPositions`, `UnannotatedBacktrackTokens`, lexer callbacks, include/macro stack state, and `LexLevel`.
- Uses `Token` source-location comparisons and annotation-token invariants.

Integration role:
- Infrastructure for parser/preprocessor lookahead.
- Preserves token streams across tentative parsing and annotation formation.

Risks:
- State machine is subtle: caching mode, backtrack stack, lexer callback, and unannotated-token snapshots must stay consistent.
- Assertions indicate strong invariants around nesting and annotation boundaries; logic bugs here would manifest as desynchronized token streams.
- `PeekAhead` temporarily exits/re-enters caching mode and mutates caches even for read-like access.

Study notes:
- Understand the two modes separately: normal caching vs backtracking with retained tokens.
- “Unannotated” backtracking exists to preserve pre-annotation token sequences, which matters when the parser later rewrites them.

## `sources/llvm-project/clang/lib/Lex/PPCallbacks.cpp`
Purpose: provides out-of-line default implementations for preprocessor callback interfaces and chained forwarding.

Important symbols and behavior:
- `PPCallbacks::~PPCallbacks()` and `PPChainedCallbacks::~PPChainedCallbacks()` are key methods, anchoring vtables out of line.
- `PPCallbacks::HasInclude` default implementation is a no-op.
- `PPChainedCallbacks::HasInclude` forwards the event to both `First` and `Second` callback objects in order.

Dependencies:
- Depends only on the callback interface types from `clang/Lex/PPCallbacks.h`.

Integration role:
- Small plumbing file ensuring stable ABI/vtable emission for callback interfaces.
- `PPChainedCallbacks` is the composition mechanism for stacking multiple preprocessor observers.

Risks:
- Minimal logic here; primary behavioral point is ordered forwarding to both chained callbacks.

Study notes:
- Important mostly as interface/ABI support rather than algorithmic code.

## `sources/llvm-project/clang/lib/Lex/PPConditionalDirectiveRecord.cpp`
Purpose: records locations and nesting regions of preprocessor conditional directives so later queries can determine whether source ranges intersect conditional regions and which conditional region contains a location.

Important symbols and behavior:
- Constructor seeds `CondDirectiveStack` with an empty `SourceLocation`, providing a root region.
- `addCondDirectiveLoc` appends directive records unless they are in system headers, and asserts monotonic source ordering.
- Query APIs:
  - `rangeIntersectsConditionalDirective` lower/upper-bounds into sorted directive locations and compares enclosing region markers.
  - `findConditionalDirectiveRegionLoc` returns the region location containing a given source location.
- Callback handlers (`If`, `Ifdef`, `Ifndef`, `Elif`, `Elifdef`, `Elifndef`, `Else`, `Endif`) update both the location list and the active region stack.
  - entering directives push current location;
  - `elif`/`else` replace the current region head;
  - `endif` records then pops.
- `getTotalMemory` reports allocated capacity footprint for the directive-location vector.

Dependencies:
- Uses `SourceManager` ordering queries and LLVM capacity helpers.
- Intended to be registered as a `PPCallbacks`-style observer for conditional directives.

Integration role:
- Supports tools/features needing structural knowledge of conditional-compilation regions, likely for refactoring, indexing, or diagnostics.

Risks:
- Assumes callbacks arrive in strict translation-unit order.
- Ignores system-header directives by design; consumers must know this is partial coverage.
- Region tracking uses stack discipline; missed callbacks or mismatch would corrupt later queries.

Study notes:
- The key abstraction is not just directive locations, but each directive’s associated “region loc” from the active nesting stack.
- Reading `rangeIntersectsConditionalDirective` alongside the mutation callbacks makes the data structure clearer.
