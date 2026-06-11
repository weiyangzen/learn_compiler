## `sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp` Chunk 1/2

**Purpose:** Implements much of Clang Sema-side code completion: collecting visible declarations, filtering/prioritizing them by context, formatting completion strings/signature help, and producing language construct completions for C/C++/Objective-C.

**Important symbols and logic:**

- `ResultBuilder`: central accumulator for `CodeCompletionResult`s. Tracks result uniqueness via `AllDeclsFound`, hides shadowed names via `ShadowMaps`, adjusts priorities, and handles filters such as `IsOrdinaryName`, `IsType`, `IsMember`, `IsObjCMessageReceiver`, etc.
- `ShadowMapEntry`: optimized storage for one or many declarations with the same name in a scope. Used to model hiding/redeclaration behavior.
- `PreferredTypeBuilder`: computes expected/preferred expression types from return statements, variable initializers, designated initializers, function args, unary/binary ops, casts, conditions, etc.
- `getSimplifiedTypeClass()` and `getDeclUsageType()`: classify declaration usage types for priority boosts when completion matches the expected type.
- `MaybeAddConstructorResults()`: expands class/class-template completion into constructor results when constructor completions are wanted.
- `CodeCompletionDeclConsumer`: adapts `VisibleDeclConsumer` lookup callbacks into completion results, including access checks.
- `AddOrdinaryNameResults()`: emits keyword/code-pattern completions by parser context, including namespaces, classes, templates, statements, expressions, Objective-C constructs, C++20 modules/concepts/coroutines, casts, loops, returns, etc.
- `CreateCodeCompletionString*`: formats macros, declarations, function templates, ObjC methods, templates, override stubs, result types, qualifiers, parameters, default args, and comments.
- Signature help path:
  - `OverloadCandidate::CreateSignatureString()`
  - `ProduceCallSignatureHelp()`
  - `ProduceConstructorSignatureHelp()`
  - `ProduceTemplateArgumentSignatureHelp()`
  - overload candidates are sorted with `isBetterOverloadCandidate`.
- Member completion path:
  - `CodeCompleteMemberReferenceExpr()`
  - `AddRecordMembersCompletionResults()`
  - ObjC property/ivar support via `AddObjCProperties()`.
- C++20 concept-aware dependent member hints:
  - `ConceptInfo` walks associated constraints and `requires` expressions to infer likely members of constrained template parameters.

**Dependencies:**

- Heavy Clang AST/Sema dependencies: declarations, expressions, type locs, templates, Objective-C AST nodes, concepts, overload resolution, lookup, scopes, diagnostics-adjacent fix-its.
- Preprocessor dependencies: macro enumeration, macro definitions, header/module search, source text extraction for default args.
- LLVM ADTs: `SmallVector`, `SmallPtrSet`, `DenseMap`, `StringMap`, `PointerUnion`, `SmallBitVector`, `StringSwitch`, sorting/utilities.
- ABI/tooling relevance: maps `Decl` kinds to `CXCursorKind` for libclang-facing completion results; formats source-level signatures and macro invocations.

**Integration role:**

This file bridges parser/Sema completion entrypoints to `CodeCompleteConsumer`. It performs semantic lookup, context classification, result construction, filtering, ranking, and final dispatch through `ProcessCodeCompleteResults()` or `ProcessOverloadCandidates()`.

**Risks and edge cases visible here:**

- Name hiding and qualification are subtle, especially C vs C++, tag namespaces, Objective-C protocols, using shadows, base classes, and hidden-but-qualifiable declarations.
- Completion priority depends on expected type, selector match, object qualifiers, base-class origin, and macro heuristics; small changes can reorder large completion sets.
- C++ explicit object parameters are handled specially in parameter formatting and member filtering.
- Concept-derived completions are heuristic and intentionally incomplete; comments note unsupported cases like richer substitutions and template-dependent nested names.
- Source extraction for default arguments can fail or return inconsistent text; code defensively handles invalid/empty ranges.
- ObjC block placeholder formatting depends on recovering useful `TypeLoc`s through typedefs/qualified/attributed types.
- Signature help intentionally skips or simplifies some cases, including variadic templates, initializer-list constructors, dependent calls, and some aggregate brace-elision behavior.

**Study notes:**

- Start with `ResultBuilder::AddResult()` / `MaybeAddResult()` to understand deduplication, hiding, and priority adjustment.
- Then follow public `SemaCodeCompletion::CodeComplete*` entrypoints to see which filters and contexts are chosen.
- Completion rendering is separate from result collection: `CodeCompletionResult::createCodeCompletionStringForDecl()` is the main formatting path.
- For member access behavior, read `CodeCompleteMemberReferenceExpr()` together with `AddRecordMembersCompletionResults()` and `ConceptInfo`.
- For signature help, follow `ProduceCallSignatureHelp()` and `ProduceConstructorSignatureHelp()` into `OverloadCandidate::CreateSignatureString()`.
