## `sources/llvm-project/clang/tools/libclang/CIndex.cpp`

**Purpose:** This chunk implements a large part of libclang’s C API for token text/location/extent, tokenization, semantic token annotation, cursor metadata queries, module/header queries, C++/ObjC/GCC-asm introspection, translation-unit memory accounting, skipped preprocessor ranges, safe execution, logging, and operator-kind spelling.

**Important symbols/configuration:**
- Token APIs: `clang_getTokenSpelling`, `clang_getTokenLocation`, `clang_getTokenExtent`, `clang_getToken`, `clang_tokenize`, `clang_disposeTokens`.
- Token annotation: `AnnotateTokensWorker`, `MarkMacroArgTokensVisitor`, `annotatePreprocessorTokens`, `clang_annotateTokensImpl`, `clang_annotateTokens`.
- Cursor queries: linkage, visibility, language, TLS, storage class, semantic/lexical parent, ObjC properties/qualifiers, C++ constructors/methods/records, enum scopedness, IBOutlet collection type.
- ABI-facing resource APIs: `clang_getCXTUResourceUsage`, `clang_disposeCXTUResourceUsage`, `clang_getSkippedRanges`, `clang_getAllSkippedRanges`, `clang_disposeSourceRangeList`.
- Runtime knobs: `LIBCLANG_NOTHREADS`, `LIBCLANG_BGPRIO_DISABLE`, `SafetyStackThreadSize`, `CXGlobalOpt_ThreadBackgroundPriorityForEditing`.

**Dependencies:** Heavily integrates with Clang internals: `ASTUnit`, `ASTContext`, `SourceManager`, `Lexer`, `Preprocessor`, `PreprocessingRecord`, `CursorVisitor`, `Decl`/`Stmt`/`Expr` subclasses, `MacroInfo`, `RawComment`, `Module`, `HeaderSearch`, and LLVM utilities such as `SmallVector`, `StringSwitch`, `CrashRecoveryContext`, `safe_malloc`, `ManagedStatic`, and thread priority support.

**Integration role:** This is a C ABI bridge over Clang’s C++ AST and preprocessing model. It translates internal locations/ranges/cursors into stable `CX*` handles, manages C-compatible allocation/disposal contracts, and adds defensive wrappers around AST traversal with concurrency checks and crash recovery. The token annotator connects raw lexer output with semantic cursors, including special handling for preprocessing records, macro expansions, macro arguments, attributes, Objective-C context-sensitive keywords, and overloaded C++ call/subscript operators.

**Risks and edge cases:**
- Tokenization explicitly refuses ranges spanning multiple files.
- `CXToken::ptr_data` stores different pointer meanings by token kind, so misuse can become ABI-fragile.
- Macro handling is subtle: `int_data[3]` is repurposed to mark function macro argument expanded locations.
- Annotation traversal uses crash recovery and an enlarged stack because recursive cursor visiting can blow the stack.
- Preprocessor annotation re-lexes raw source and uses `goto reprocess`, making directive boundary behavior important.
- Availability merging mutates effective `AvailabilityAttr` objects while deduplicating platform entries.
- Many APIs return empty/null/default values instead of diagnostics when cursors or translation units are invalid.

**Study notes:** Read this chunk as libclang’s “semantic projection” layer: it does not own the AST, but exposes selected AST, preprocessor, module, comment, and memory data through C-safe wrappers. Pay particular attention to ownership conventions: tokens use `safe_malloc` plus `clang_disposeTokens`, resource usage stores a released `std::vector` behind `void *`, source range lists use `new[]`, and many strings require `clang_disposeString`.
