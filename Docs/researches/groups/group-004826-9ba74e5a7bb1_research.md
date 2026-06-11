## `sources/llvm-project/clang/lib/AST/CXXInheritance.cpp`

Purpose: implements C++ inheritance graph queries on `CXXRecordDecl` and path-tracking in `CXXBasePaths`, including base reachability, ambiguity detection, member-name lookup through bases, final overrider computation, and indirect primary virtual base discovery.

Important symbols/configuration:
- `CXXBasePaths::isAmbiguous`, `clear`, `swap` manage recorded inheritance traversal state.
- `CXXRecordDecl::isDerivedFrom`, `isVirtuallyDerivedFrom`, `isProvablyNotDerivedFrom`, `forallBases`, `lookupInBases` are the main public hierarchy queries.
- `CXXRecordDecl::FindBaseClass` and `FindVirtualBaseClass` are small match predicates used during traversal.
- `OverridingMethods` and `FinalOverriderCollector` build `CXXFinalOverriderMap` for virtual dispatch analysis.
- `getIndirectPrimaryBases` / `AddIndirectPrimaryBases` use `ASTRecordLayout` to recover virtual primary-base relationships.

Dependencies:
- Heavy use of AST declarations/types: `DeclCXX.h`, `Type.h`, `DeclTemplate.h`, `RecordLayout.h`.
- Uses canonicalization (`getCanonicalDecl`, `getCanonicalType`) to make equality and caching stable.
- Relies on LLVM containers (`DenseMap`, `SmallVector`) for per-traversal state and override maps.

Integration role:
- Core support for semantic analysis and layout/vtable reasoning elsewhere in Clang.
- `lookupInBases` is the central recursive engine; callers vary behavior via flags on `CXXBasePaths` and predicates.
- Dependent-base handling is explicitly integrated with template rules via `LookupInDependent` and `isCurrentInstantiation`.

Risks:
- `lookupInBases` mixes traversal, ambiguity accounting, access propagation, dependent-type handling, and path recording; regressions here can affect name lookup, access control, and template semantics simultaneously.
- The ambiguity filtering after traversal is explicitly `O(N^2)`.
- `getFinalOverriders` contains a FIXME about reading `Overriding` during `remove_if`, which is a maintainability/correctness hotspot.

Study notes:
- Read `lookupInBases` first; most other APIs are thin wrappers over it.
- Track three independent concerns during traversal: subobject counting, recorded path state, and dependent/virtual-base special cases.
- The final overrider logic is recursive over bases, but caches virtual-base results to avoid repeated walks.

## `sources/llvm-project/clang/lib/AST/Comment.cpp`

Purpose: implements core comment-AST node behavior plus declaration classification logic used to attach semantic metadata from documented declarations to parsed comments.

Important symbols/configuration:
- Static assertions enforce that comment AST node classes and `DeclInfo` are trivially destructible because they are bump-allocated.
- `Comment::getCommentKindName`, `child_begin`, `child_end` provide dynamic dispatch over generated comment node kinds from `CommentNodes.inc`.
- `TextComment::isWhitespaceNoCache` and `ParagraphComment::isWhitespaceNoCache` normalize whitespace-only detection.
- `DeclInfo::fill` classifies the attached `Decl` into function/class/variable/template/etc and extracts parameters, return type, template parameters, and variadic-ness.
- `lookThroughTypedefOrTypeAliasLocs` and `getFunctionTypeLoc` recover function-like signatures even through aliases / wrappers such as single-argument template specializations.

Dependencies:
- Depends on `Decl`, `DeclObjC`, `DeclTemplate`, type-location APIs, and generated node tables in `CommentNodes.inc`.
- Uses `ASTContext`-side type/source information rather than raw tokens.

Integration role:
- Bridges parsed comments with declaration metadata used later by comment semantic analysis.
- Makes typedefs, type aliases, and some wrapper types look function-like for documentation commands such as `\param` / `\returns`.

Risks:
- `DeclInfo::fill` is a large `Decl::Kind` switch; adding new decl kinds without updating it can silently degrade documentation semantics.
- Function-wrapper detection for template specializations is intentionally heuristic and narrow.
- Whitespace detection in paragraphs only accepts `TextComment` children; mixed inline nodes make the paragraph non-whitespace.

Study notes:
- Generated node-kind dispatch is central; `CommentNodes.inc` drives both kind names and child iteration checks.
- `DeclInfo::fill` is the key entry point if researching why doc commands behave differently across declaration kinds.

## `sources/llvm-project/clang/lib/AST/CommentBriefParser.cpp`

Purpose: extracts a brief description string from tokenized comments by scanning the first paragraph, explicit brief commands, and returns commands.

Important symbols/configuration:
- `cleanupBrief` compresses whitespace, trims ends, and normalizes newlines to spaces.
- `BriefParser::Parse` tracks `InFirstParagraph`, `InBrief`, and `InReturns` to choose which text to accumulate.
- `Traits.getCommandInfo` drives recognition of brief, returns, and block commands.

Dependencies:
- Consumes tokens from `CommentLexer` and command metadata from `CommentCommandTraits`.
- Uses `clang::isWhitespace` and LLVM string helpers.

Integration role:
- Produces the short summary text likely used by higher-level comment consumers without constructing the full comment AST.
- Honors explicit Doxygen-style `\brief` and `\returns` semantics over raw first-paragraph text.

Risks:
- Behavior is deliberately simple; unsupported token kinds are dropped.
- Paragraph boundary handling depends on lexer newline/tokenization conventions.
- If both brief and returns text exist, brief wins, otherwise returns text is used as fallback.

Study notes:
- This is intentionally not a full parser; it is a lightweight summary extractor.
- The state machine is small enough to reason about directly from `Parse`.

## `sources/llvm-project/clang/lib/AST/CommentCommandTraits.cpp`

Purpose: defines lookup, registration, typo correction, and ID management for documentation command metadata.

Important symbols/configuration:
- Builtin command table comes from `CommentCommandInfo.inc`.
- `CommandTraits::registerCommentOptions` registers user-configured block commands from `CommentOptions`.
- `getCommandInfoOrNULL` / `getCommandInfo` unify builtin and dynamically registered commands.
- `getTypoCorrectCommandInfo` performs edit-distance-1 correction, excluding one-character impostors.
- `createCommandInfoWithName` allocates custom `CommandInfo` objects in a bump allocator and assigns compact IDs.

Dependencies:
- Depends on `CommentOptions`, generated command metadata, and `llvm::BumpPtrAllocator`.
- ID capacity is constrained by `CommandInfo::NumCommandIDBits`.

Integration role:
- Shared command metadata service for lexer, brief parser, parser, and semantic analysis.
- Dynamic registration supports unknown commands and user-provided block commands without touching builtin tables.

Risks:
- Registered-command lookup is linear by name and by ID offset into `RegisteredCommands`.
- ID-space overflow is guarded only by an `assert`.
- Typo correction returns a result only on a unique best match, so ambiguous near-matches intentionally fall through.

Study notes:
- Distinguish builtin commands from registered commands; many downstream behaviors depend on flags embedded in `CommandInfo`.
- The allocator-backed lifetime means command descriptors are effectively parser-context singletons.

## `sources/llvm-project/clang/lib/AST/CommentLexer.cpp`

Purpose: tokenizes raw comment text into the documentation-comment token stream, including commands, verbatim blocks/lines, HTML tags, HTML character references, text, and synthesized newlines across adjacent comments.

Important symbols/configuration:
- `Lexer::lex` is the top-level state machine over comment boundaries (`LCS_*`) and intra-comment parser modes (`LS_*`).
- `skipTextToken` defines which characters break text and includes special handling for quoted text where commands are ignored.
- Command lexing supports escape sequences, normal commands, typo diagnostics, unknown-command diagnostics, and hardcoded LaTeX `\fX` formulas.
- Verbatim support is split across `setupAndLexVerbatimBlock`, `lexVerbatimBlockFirstLine`, `lexVerbatimBlockBody`, `setupAndLexVerbatimLine`, `lexVerbatimLineText`.
- HTML support includes entity resolution, start/end-tag tokenization, attribute tokens, and stateful cross-line tag lexing.

Dependencies:
- Uses `CommentCommandTraits`, `DiagnosticComment`, generated HTML tag/reference tables, `ConvertUTF`, and `SourceManager`.
- Relies on comment extraction assumptions: consecutive comments separated only by whitespace, valid C comment termination, etc.

Integration role:
- This is the front door for the whole comment parsing pipeline; downstream parser/sema rely on its token kinds and synthesized newlines.
- Also performs early diagnostics for unknown or typo-correctable commands.

Risks:
- State interactions are intricate, especially across comment boundaries while inside HTML-start-tag or verbatim modes.
- Several helpers are intentionally “dumb” or assumption-heavy (`findCCommentEnd`, BCPL newline escaping rules, HTML single-block constraints).
- Invalid HTML/entity syntax often falls back to plain text, which can mask malformed input unless later stages diagnose it.

Study notes:
- Read `lexCommentText` after `lex`; most token-kind behavior is centralized there.
- Separate “comment container” state from “current tokenization sublanguage” state when tracing behavior.
- Generated `.inc` tables are essential for HTML name resolution and tag classification.

## `sources/llvm-project/clang/lib/AST/CommentParser.cpp`

Purpose: builds the structured comment AST from lexer tokens, including paragraphs, block commands, inline commands, HTML tags, and verbatim constructs, with limited text retokenization for command arguments.

Important symbols/configuration:
- `TextTokenRetokenizer` re-slices consecutive `tok::text` tokens to parse words, types, delimited direction args, and `\par` headings.
- `Parser::parseBlockCommand`, `parseInlineCommand`, `parseHTMLStartTag`, `parseHTMLEndTag`, `parseParagraphOrBlockCommand`, `parseVerbatimBlock`, `parseVerbatimLine`, `parseFullComment` define the grammar.
- Argument parsing distinguishes generic words, throw/type arguments, and `\par` heading text.
- Uses `Sema` builder callbacks (`actOn...`) rather than constructing AST nodes directly.

Dependencies:
- Depends on `CommentLexer`, `Comment.h`, `CommentCommandTraits`, `CommentSema`, and diagnostics.
- Uses `SourceManager` for line-sensitive HTML-tag diagnostics.

Integration role:
- Middle stage between tokenization and semantic validation/AST finalization.
- Retokenization allows command-argument parsing without complicating the lexer.

Risks:
- Grammar is permissive and recovers by stopping paragraphs or skipping malformed HTML attribute sequences.
- `TextTokenRetokenizer` has manual buffer/putback logic; off-by-one mistakes here would be subtle.
- Paragraph/block-command boundary behavior is tightly coupled to newline synthesis and lexer token shapes.

Study notes:
- The parser is builder-oriented: almost every successful parse action delegates node creation/validation to `Sema`.
- `parseParagraphOrBlockCommand` is the main control-flow hub for ordinary comment content.

## `sources/llvm-project/clang/lib/AST/CommentSema.cpp`

Purpose: performs semantic checks and final AST construction for parsed documentation comments, tying commands to the attached declaration and issuing diagnostics/fix-its.

Important symbols/configuration:
- `Sema::setDecl` initializes `DeclInfo` for the documented declaration.
- `actOn...` methods allocate AST nodes and attach parsed data.
- Validation routines include `checkFunctionDeclVerbatimLine`, `checkContainerDeclVerbatimLine`, `checkContainerDecl`, `checkBlockCommandEmptyParagraph`, `checkReturnsCommand`, `checkBlockCommandDuplicate`, `checkDeprecatedCommand`.
- Parameter/template-parameter handling is done through `actOnParamCommand...`, `actOnTParamCommand...`, and `resolveParamCommandIndexes`.
- HTML balancing is tracked with `HTMLOpenTags`; start/end-tag validation is incremental.

Dependencies:
- Depends on declaration/type metadata through `DeclInfo`, `Decl`, `DeclTemplate`, Objective-C decls, attributes, preprocessor macro lookup, and typo correction helpers.
- Uses command properties from `CommentCommandTraits` and diagnostics from `DiagnosticComment`.

Integration role:
- Final semantic layer of the comment pipeline: parser shapes syntax, this file validates meaning against the documented declaration.
- Generates user-facing diagnostics and fix-its, including deprecation-attribute insertion suggestions.

Risks:
- Many checks are declaration-kind-sensitive; missing `DeclInfo` coverage or new command flags can cause mismatches.
- Typo correction and duplicate detection intentionally depend on partial state such as orphaned params or previously-seen commands.
- HTML open-tag stack persists until `actOnFullComment`, so parser recovery affects later diagnostics.

Study notes:
- `DeclInfo::fill` in `Comment.cpp` is a prerequisite for understanding most `Sema` decisions here.
- The parameter-resolution logic is two-pass: exact resolution first, typo suggestions second.
- `checkDeprecatedCommand` is notable for source-level fix-it generation using `Preprocessor` spelling lookup.

## `sources/llvm-project/clang/lib/AST/ComparisonCategories.cpp`

Purpose: provides AST-side metadata lookup for C++20 three-way comparison category types and their well-known result objects.

Important symbols/configuration:
- `getComparisonCategoryForBuiltinCmp` maps builtin operand categories to `StrongOrdering` / `PartialOrdering` or no result.
- `ComparisonCategoryInfo::ValueInfo::hasValidIntValue` and `getIntValue` recover the integer representation of category objects via constant evaluation of the single-field STL object.
- `ComparisonCategoryInfo::lookupValueInfo` finds static member objects like `less`, `equal`, `unordered`.
- `ComparisonCategories::lookupInfo`, `lookupInfoForType`, `getInfoForType` lazily cache `std::partial_ordering`, `std::weak_ordering`, `std::strong_ordering`.
- `getCategoryString`, `getResultString`, `getPossibleResultsForType` define name and result-set mappings.

Dependencies:
- Uses AST declaration lookup in namespace `std`, constant-expression evaluation on `VarDecl`, and canonical `CXXRecordDecl` identity.
- Depends on `ASTContext` identifier tables and decl-context lookup.

Integration role:
- Central metadata service for semantic handling of `<=>` and the standard comparison category library types.
- Avoids hardcoding full type definitions beyond expected naming and one-field-object layout.

Risks:
- Assumes standard-library comparison result objects are static members of the corresponding record type and have a one-field integral/enum layout.
- Namespace/type lookup takes the first matching decl from lookup results.
- Only builtin integral, enum, floating, and object-pointer comparison categories are handled here.

Study notes:
- There are two lookup paths: by abstract category enum and by concrete `QualType`.
- The constant-evaluation path is important if studying how Clang materializes category result values.

## `sources/llvm-project/clang/lib/AST/ComputeDependence.cpp`

Purpose: computes `ExprDependence` flags for a large cross-section of expression AST nodes, encoding type/value/instantiation/unexpanded-pack/error dependence used by template semantics and recovery.

Important symbols/configuration:
- This file is a dense overload set of `clang::computeDependence(...)` for specific expression node types.
- Common helpers such as `toExprDependenceAsWritten`, `toExprDependenceForImpliedType`, `turnTypeToValueDependence`, and `turnValueToTypeDependence` are heavily used to translate type/template dependence into expression dependence.
- Special-case logic appears in nodes with tricky standard rules: `UnaryOperator` for address-of constant evaluation, `UnaryExprOrTypeTraitExpr` for `alignof`, `DeclRefExpr`, `MemberExpr`, `OverloadExpr`, `ConceptSpecializationExpr`, `PackIndexingExpr`, `RecoveryExpr`, and coroutine/lambda/template-dependent nodes.

Dependencies:
- Depends on most AST expression headers: `Expr`, `ExprCXX`, `ExprConcepts`, `ExprObjC`, `ExprOpenMP`, plus declaration metadata and dependence-flag utilities.
- Uses `ASTContext` and constant-evaluation APIs for some rules.

Integration role:
- Core semantic utility invoked when constructing or updating AST expressions so later template instantiation, diagnostics, and semantic analyses can rely on cached dependence bits.
- Encodes standard wording in executable form across many expression kinds.

Risks:
- This is specification-dense code; small flag mistakes can propagate widely into template parsing, overload resolution, and diagnostics.
- Many overloads intentionally mask or preserve only subsets of dependence bits; these transforms are subtle.
- Several comments mark nontrivial interpretation choices or implementation approximations.

Study notes:
- Group the functions by pattern: pure propagation, type-as-written plus subexpr, special standard rule, or recovery/error propagation.
- `DeclRefExpr`, `MemberExpr`, `OverloadExpr`, and pack-related nodes are high-value study points because they encode many template corner cases.
- Watch for cases where type dependence is intentionally stripped or converted into value dependence.

## `sources/llvm-project/clang/lib/AST/DataCollection.cpp`

Purpose: extracts a canonicalized macro-expansion stack string for a `SourceLocation`.

Important symbols/configuration:
- `printMacroName` appends the immediate macro name and a trailing space.
- `getMacroStack` walks `SourceLocation` expansion parents via `SourceManager::getImmediateMacroCallerLoc` until reaching a file location.

Dependencies:
- Uses `Lexer::getImmediateMacroName`, `SourceManager`, and `ASTContext`.

Integration role:
- Provides a simple data-collection utility for grouping or comparing locations by macro-expansion provenance.
- The equality property is explicit: identical returned strings imply same macro expansion chain and order.

Risks:
- String identity depends on macro names and order only; it does not encode source offsets or argument details.
- Trailing-space formatting is deliberate and part of collision avoidance when concatenating names.

Study notes:
- This file is small and standalone.
- The returned stack is ordered from innermost expansion outward because the walk starts at the queried `Loc` and climbs callers.
