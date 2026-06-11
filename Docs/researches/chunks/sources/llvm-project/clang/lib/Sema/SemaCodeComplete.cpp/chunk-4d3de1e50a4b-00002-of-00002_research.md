## `sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp`

This chunk implements many context-specific Clang semantic code-completion entry points, mostly in `SemaCodeCompletion`. It builds `CodeCompletionContext`s, populates `ResultBuilder`s, performs semantic lookup through `SemaRef`, and forwards results through `HandleCodeCompleteResults`.

Important visible areas:

- C/C++ completions:
  - `CodeCompleteOffsetOfDesignator` completes fields for `offsetof`, including inherited fields and fields exposed through `using`.
  - `CodeCompleteInitializer` prefers the initialized declaration’s type and ignores the declaration itself.
  - `CodeCompleteKeywordAfterIf` and `CodeCompleteAfterIf` add `constexpr`, `consteval`, `else`, and `else if` patterns depending on language mode and code-pattern settings.
  - `CodeCompleteQualifiedId` handles `a::b::`-style completion, including invalid scope specifiers, dependent nested-name-specifiers, concept-constrained type parameters, declaration-context simulation, and override-call suggestions.
  - `CodeCompleteUsing`, `CodeCompleteUsingDirective`, namespace completions, operator-name completions, constructor initializer completions, lambda capture completions, and `= default` / `= delete` suggestions are all implemented here.

- Objective-C completions:
  - Directive, visibility, statement, expression, property attribute, getter/setter, protocol/interface/category/implementation, message-send, selector, method declaration, property synthesis, and KVC/KVO accessor completions are covered.
  - Helpers such as `AddObjCMethods`, `FindImplementableMethods`, `AddSuperSendCompletion`, and `AddObjCKeyValueCompletions` traverse Objective-C containers, protocols, categories, superclasses, implementations, and global method pools.
  - Selector de-duplication uses `VisitedSelectorSet`; implementable method tracking uses `KnownMethodsMap`.

- Preprocessor and include completions:
  - `CodeCompletePreprocessorDirective` emits directive patterns including conditionals, include/import/include_next, define/undef, diagnostics, pragma, and C23 `#embed`.
  - `CodeCompletePreprocessorMacroName` and `CodeCompletePreprocessorExpression` complete macros and `defined(...)`.
  - `CodeCompleteIncludedFile` enumerates include directories via Clang header search and VFS, handles quoted vs angled includes, frameworks, system headers, extensionless headers, symlinks, deduplication, and caps very large directories at 2500 entries.

Key dependencies and integration points:

- Uses Clang semantic infrastructure: `Sema`, `Scope`, `DeclContext`, `LookupVisibleDecls`, `LookupQualifiedName`, `RequireCompleteDeclContext`, `ASTContext`, `QualType`, `ParsedType`, and many AST declaration classes.
- Uses code completion infrastructure: `CodeCompleteConsumer`, `CodeCompletionContext`, `CodeCompletionResult`, `CodeCompletionBuilder`, `CodeCompletionAllocator`, `CodeCompletionTUInfo`, and local `ResultBuilder` filters.
- Uses preprocessor/header infrastructure: `Preprocessor`, macro tables, `HeaderSearch`, `DirectoryLookup`, `FileManager`, and `llvm::vfs::FileSystem`.
- Language behavior is gated by `LangOptions`: `CPlusPlus11/17/20/23`, `C23`, `ObjC`, `Modules`, `ObjCWeak`, GC mode, and code-pattern availability.
- Consumer behavior is controlled by `CodeCompleter` flags such as `includeGlobals()`, `includeMacros()`, `loadExternal()`, `includeCodePatterns()`, and `includeNamespaceLevelDecls()`.

Risks and edge cases visible in this chunk:

- Some functions explicitly check `CodeCompleter`, while many assume it is non-null before dereferencing; callers likely enforce this, but this chunk itself is not uniform.
- Objective-C global method pool loading can force external selector reads, which may be expensive.
- Include-file completion does filesystem enumeration and symlink status checks; it mitigates huge directories with a 2500-entry cap.
- `CodeCompleteQualifiedId` has a FIXME noting a dead-looking `template` completion path because results are checked for emptiness before adding.
- Completion ranking and filtering are highly context-sensitive; small changes to priorities, ignored decls, or scope entry/exit can alter user-visible ordering.
- Several Objective-C helpers recursively walk protocols, categories, implementations, and superclasses, so selector de-duplication is essential to avoid duplicate completions.

Study notes:

- Most routines follow the same pattern: construct `ResultBuilder`, optionally enter a scope, add semantic lookup results and synthetic patterns, exit scope, then call `HandleCodeCompleteResults`.
- `CodeCompletionBuilder` chunks distinguish typed text, placeholders, informative text, result types, punctuation, horizontal space, and vertical space.
- The chunk shows how Clang completion blends AST-aware lookup with hand-authored language patterns.
- Objective-C completion is notably richer than simple lookup: it infers receiver types, suggests `super` forwarding calls, synthesizes KVC/KVO accessors, and uses selector prefixes already typed by the user.
- Include completion is ABI/tooling-relevant in the sense that it depends on Clang’s virtual filesystem and header search model rather than raw host filesystem paths alone.
