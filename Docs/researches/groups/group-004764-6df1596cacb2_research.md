## `sources/llvm-project/clang/include/clang/AST/Comment.h`
- Purpose: defines Clang’s structured documentation comment AST, from leaf text nodes up to `FullComment` attached to a declaration.
- Important symbols: `CommentKind` from `CommentNodes.inc`; base `Comment` with shared source location/range and packed bitfields; inline nodes like `TextComment`, `InlineCommandComment`, `HTML*TagComment`; block nodes like `ParagraphComment`, `BlockCommandComment`, `ParamCommandComment`, `TParamCommandComment`, verbatim nodes, `DeclInfo`, and `FullComment`.
- Dependencies: `CommentCommandTraits.h` for command IDs/names, AST declaration/type forward declarations for semantic attachment, LLVM `ArrayRef`/`StringRef`, and `SourceLocation`/`SourceRange`.
- Integration role: this is the central data model produced by the comment lexer/parser/sema pipeline and consumed by visitors, renderers, diagnostics, and declaration documentation queries.
- Risks: bit widths are tightly coupled to `CommandInfo::NumCommandIDBits`; `CommandMarkerKind` values are explicitly diagnostics-sensitive; several child iterators use `reinterpret_cast` over `ArrayRef` storage; whitespace state is lazily cached in mutable bits; some verbatim constructors hardcode `CMK_At` with `FIXME` source-fidelity comments.
- Study notes: source ranges are incrementally widened by setters like `setArgs`, `setParagraph`, `setAttrs`; `DeclInfo::fill()` is lazy through `FullComment::getDeclInfo()`; parameter/template-parameter references are stored unresolved first and validated later.

## `sources/llvm-project/clang/include/clang/AST/CommentBriefParser.h`
- Purpose: declares a lightweight parser that extracts a “brief description” from a comment token stream.
- Important symbols: `BriefParser`, constructor taking `Lexer` and `CommandTraits`, `Parse()`, and internal `ConsumeToken()`/`Tok`.
- Dependencies: `CommentLexer.h` and indirectly command metadata for deciding which commands count as brief/returns-like.
- Integration role: a cheaper alternative to full AST construction when callers only need summary text.
- Risks: it is intentionally heuristic, not a full parser; correctness depends on token classification from the lexer and command traits.
- Study notes: the documented priority order is `\brief`/`\short`, then first paragraph, then `\result`/`\return`/`\returns`.

## `sources/llvm-project/clang/include/clang/AST/CommentCommandTraits.h`
- Purpose: defines metadata for documentation commands and the registry/lookup API used during lexing and parsing.
- Important symbols: `CommandInfo` bitfield flags (`IsInlineCommand`, `IsParamCommand`, `IsVerbatimBlockCommand`, etc.), `NumCommandIDBits = 20`, `CommandTraits::KnownCommandIDs`, lookup APIs, and registration APIs for unknown/custom block commands.
- Dependencies: `CommentOptions`, LLVM allocator/container utilities, and generated command lists from `CommentCommandList.inc`.
- Integration role: shared classification layer for lexer tokenization, parser behavior, semantic checks, typo correction, and alias handling.
- Risks: field order/layout is tablegen-coupled; ID space is size-limited; `getCommandInfo()` assumes success and calls `llvm_unreachable`; dynamically registered commands must remain allocator-backed for stable storage.
- Study notes: builtin command metadata is separate from runtime-registered commands; `registerCommentOptions` is the extension hook for user-configured commands.

## `sources/llvm-project/clang/include/clang/AST/CommentCommands.td`
- Purpose: TableGen source of truth for supported documentation commands and their semantic flags.
- Important symbols: declarative bases such as `InlineCommand`, `BlockCommand`, `VerbatimBlockCommand`, `VerbatimLineCommand`, `PropertyCommand`, plus the large `def` inventory for Doxygen and HeaderDoc commands.
- Dependencies: consumed by a TableGen backend that must emit the command list / builtin `CommandInfo` tables referenced elsewhere.
- Integration role: drives generated command IDs, names, and behavior flags used across `CommandTraits`, lexer, parser, and sema.
- Risks: comments already note semantic mismatches (`internal`/`parblock` are “actually not verbatim blocks”, `link` conflict note, special lexer handling for `f$`/`f(`/`f[`/`f{`); changing names/flags impacts parsing behavior repo-wide.
- Study notes: `multiclass VerbatimBlockCommand` encodes begin/end command pairs; `NumArgs` is only generic metadata and `\param` / `\tparam` are explicitly handled elsewhere.

## `sources/llvm-project/clang/include/clang/AST/CommentDiagnostic.h`
- Purpose: AST-layer forwarding header for comment diagnostics.
- Important symbols: none beyond inclusion of `clang/Basic/DiagnosticComment.h`.
- Dependencies: `DiagnosticComment.h`.
- Integration role: gives AST/comment code a stable include path for comment-specific diagnostic IDs/messages.
- Risks: no logic here; only layering/indirection concerns.
- Study notes: actual diagnostics live outside this file.

## `sources/llvm-project/clang/include/clang/AST/CommentHTMLNamedCharacterReferences.td`
- Purpose: TableGen list of named HTML character references supported in comments.
- Important symbols: `NCR<spelling, codePoint>` records and the explicit entity list (`copy`, `lt`, Greek letters, math symbols, accented letters, etc.).
- Dependencies: intended for generated lookup tables used by comment HTML/entity handling.
- Integration role: backs lexer-side entity decoding such as `&lt;` and Doxygen-compatible named references.
- Risks: explicitly not full HTML5 coverage; there are documented Doxygen-vs-HTML5 divergences (`ygrave`, `Ycirc` note, omitted `Ygrave`); behavior is whitelist-based and case variants are enumerated manually.
- Study notes: comments state the supported set follows Doxygen, not the full HTML standard.

## `sources/llvm-project/clang/include/clang/AST/CommentHTMLTags.td`
- Purpose: TableGen definitions for supported HTML tags in comments and basic attribute safety metadata.
- Important symbols: `Tag` with `EndTagOptional` / `EndTagForbidden`; supported tags like `p`, `br`, `img`, `table`, `details`; `Attribute` and `EventHandlerContentAttribute` with `IsSafeToPassThrough`.
- Dependencies: intended for generated tag/property tables used by parser/sema/rendering/sanitization code.
- Integration role: central declarative policy for which inline HTML constructs are recognized and how closing-tag rules and attribute pass-through are interpreted.
- Risks: the file itself warns the current model is a denylist-shaped design and should ideally become an allowlist; that matters for untrusted input handling.
- Study notes: optional/forbidden end-tag flags encode HTML validation expectations, not just pretty-printing.

## `sources/llvm-project/clang/include/clang/AST/CommentLexer.h`
- Purpose: defines the structured comment lexer and token representation.
- Important symbols: `tok::TokenKind`; `Token` with kind-specific accessors over `IntVal`/`TextPtr`; `Lexer` state machines for normal text, verbatim blocks/lines, and HTML tags; HTML entity resolution helpers.
- Dependencies: diagnostics, source management, `CommandTraits`, LLVM allocator/string utilities.
- Integration role: first stage of comment processing, converting raw comment buffers into command-aware tokens for both `BriefParser` and full `Parser`.
- Risks: token accessors rely on kind-specific `assert`s; `TextPtr` lifetime depends on source buffers or allocator-owned synthesized text; state transitions are nontrivial across BCPL/C comments, verbatim bodies, HTML tags, and `ParseCommands=false` mode.
- Study notes: `CommentEnd` excludes the trailing comment closer, line-start `*` decorations are stripped, and builtin/runtime command traits directly affect whether text becomes command tokens.

## `sources/llvm-project/clang/include/clang/AST/CommentParser.h`
- Purpose: declares the full Doxygen-style parser that builds comment AST nodes via semantic actions.
- Important symbols: `Parser`, single-token lookahead `Tok`, extra pushback buffer `MoreLATokens`, specialized argument parsers (`parseParamCommandArgs`, `parseThrowCommandArgs`, `parseParCommandArgs`), and node parsers for block/inline/HTML/verbatim/full comments.
- Dependencies: `Comment.h`, `CommentLexer.h`, `CommentSema.h`, diagnostics, source manager, allocator.
- Integration role: syntax layer between tokenization and semantic validation/AST allocation.
- Risks: pushback ordering is subtle; many grammar cases depend on `CommandTraits` classification rather than token kind alone; hidden `TextTokenRetokenizer` coupling suggests secondary tokenization paths for argument parsing.
- Study notes: `isTokBlockCommand()` shows the main command classification rule, and `parseFullComment()` is the top-level entry point.

## `sources/llvm-project/clang/include/clang/AST/CommentSema.h`
- Purpose: semantic analysis and AST-construction API for documentation comments.
- Important symbols: `Sema::actOn*` builders for all node kinds, `setDecl`, `copyArray`, semantic state like `ThisDeclInfo`, `TemplateParameterDocs`, `BriefCommand`, `HeaderfileCommand`, and `HTMLOpenTags`, plus private validation/resolution helpers.
- Dependencies: `Comment.h`, diagnostics, source locations, LLVM string containers, declaration/preprocessor forward declarations, and mutable `CommandTraits`.
- Integration role: binds parsed comments to declaration context, resolves `\param` / `\tparam` references, determines inline render kinds, validates duplicate/empty/returns/container commands, and finalizes `FullComment`.
- Risks: behavior is highly stateful and declaration-sensitive; semantic checks depend on successfully inspecting the attached declaration; HTML balancing and parameter resolution can emit diagnostics based on partial parse state.
- Study notes: this is where lazy `DeclInfo` population and semantic name resolution meet; `getInlineCommandRenderKind` is the policy hook for display semantics.

## `sources/llvm-project/clang/include/clang/AST/CommentVisitor.h`
- Purpose: provides CRTP visitors for traversing `Comment` AST hierarchies.
- Important symbols: `CommentVisitorBase`, `visit(PTR(Comment))` switch over `CommentKind`, fallback-generated `visitSubclass` methods via `CommentNodes.inc`, and `CommentVisitor` / `ConstCommentVisitor`.
- Dependencies: `Comment.h`, LLVM pointer utilities, `llvm_unreachable`.
- Integration role: standard traversal adapter for renderers, analyzers, and transformations over comment AST nodes.
- Risks: missing overrides silently fall back to parent handlers; default `visitComment` returns default-constructed `RetTy`; unknown kinds abort.
- Study notes: the pointer-policy template avoids duplicating const and non-const visitor logic.

## `sources/llvm-project/clang/include/clang/AST/ComparisonCategories.h`
- Purpose: models C++20 three-way comparison category types and their standard-library result objects.
- Important symbols: `ComparisonCategoryType`, `ComparisonCategoryResult`, `commonComparisonType`, `getComparisonCategoryForBuiltinCmp`, `ComparisonCategoryInfo` with nested `ValueInfo`, and cache container `ComparisonCategories`.
- Dependencies: AST declarations (`ASTContext`, `CXXRecordDecl`, `VarDecl`, `QualType`, `NamespaceDecl`), LLVM `APSInt`/`DenseMap`, and STL optional/vector/array support.
- Integration role: lets AST/Sema map language comparison semantics onto stdlib category record declarations and constant result objects like `less`, `equal`, or `unordered`.
- Risks: several APIs assert on successful lookup/evaluation; cache keys use `char`-cast enum values; `commonComparisonType` relies on enum ordering to encode weakening semantics.
- Study notes: `makeWeakResult` downgrades `Equal` to `Equivalent` for non-strong categories, which is a core semantic distinction.

## `sources/llvm-project/clang/include/clang/AST/ComputeDependence.h`
- Purpose: declares helper functions that compute template/value/type dependence flags for many expression node kinds.
- Important symbols: the large overload set of `computeDependence(...)` for specific `Expr` subclasses, plus variants taking `ASTContext`, `TemplateDepth`, or `CanThrowResult`.
- Dependencies: `DependenceFlags.h`, exception specification types, LLVM/Clang forward declarations for a large portion of the expression AST.
- Integration role: expression constructors can delegate dependence computation to these helpers instead of embedding logic in every node type.
- Risks: the header comment is important: these are called from `Expr` constructors, so implementations must avoid touching incompletely initialized state; the overload surface must stay synchronized with newly added expression classes.
- Study notes: this file is purely an interface/contract surface; the real dependency rules live in corresponding implementation files.

## `sources/llvm-project/clang/include/clang/AST/CurrentSourceLocExprScope.h`
- Purpose: tracks the current default-argument/default-initializer context used when evaluating source-location builtins like `__builtin_LINE`.
- Important symbols: `CurrentSourceLocExprScope`, `getDefaultExpr()`, and nested RAII `SourceLocExprScopeGuard`.
- Dependencies: only `Expr` and `assert`.
- Integration role: lightweight contextual state object for semantic/evaluation code that needs source-location builtin behavior to respect default-expression rules.
- Risks: nested guards only install a new scope when none is active, so inner scopes intentionally preserve the outer default-expression context rather than override it.
- Study notes: the object is tiny and copyable; the guard itself is non-copyable and restores prior state in its destructor.

## `sources/llvm-project/clang/include/clang/AST/DataCollection.h`
- Purpose: helper APIs for collecting normalized data from AST nodes, especially statement data collection.
- Important symbols: `getMacroStack(SourceLocation, ASTContext&)` and overloaded `addDataToConsumer` templates for `StringRef`, `QualType`, and integral/enum-like data.
- Dependencies: `ASTContext.h`, LLVM `StringRef`, and template type traits used in the generic overload.
- Integration role: utility layer for analysis code that hashes or serializes AST features, with the header comment explicitly pointing to generated `StmtDataCollectors.inc` usage.
- Risks: the generic integral overload serializes raw bytes of the in-memory value, which is fine for same-process consumers but not a portable/stable external format; the expected consumer interface (`update(StringRef)`) is convention-based, not enforced by a concept.
- Study notes: `getMacroStack` is for expansion provenance rather than token text; `QualType` is normalized through `getAsString()`, which may matter for canonicalization expectations.
