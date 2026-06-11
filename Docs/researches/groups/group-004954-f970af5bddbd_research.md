## `sources/llvm-project/clang/lib/Parse/ParseObjc.cpp`

Purpose: implements Clang parser support for Objective-C declarations, types, methods, statements, expressions, literals, and message sends, then hands parsed structures to `Sema`/`SemaObjC`.

- Important entry points:
  - `ParseObjCAtDirectives` dispatches top-level `@...` directives such as `@interface`, `@protocol`, `@implementation`, `@class`, `@end`, property impl directives, and `@import`.
  - `ParseObjCAtInterfaceDeclaration`, `ParseObjCAtProtocolDeclaration`, `ParseObjCAtImplementationDeclaration` are the main container parsers.
  - `ParseObjCInterfaceDeclList` parses contents of interfaces/protocols/categories, including methods, properties, nested declarations, and `@required/@optional`.
  - `ParseObjCMethodDecl`, `ParseObjCMethodPrototype`, `ParseObjCMethodDefinition` parse selector syntax, parameter types, optional C-style variadics, and defer method bodies.
  - Expression/statement parsers include `ParseObjCAtStatement`, `ParseObjCAtExpression`, `ParseObjCMessageExpression`, `ParseObjCArrayLiteral`, `ParseObjCDictionaryLiteral`, `ParseObjCBoxedExpr`, `ParseObjCSelectorExpression`, `ParseObjCProtocolExpression`, `ParseObjCEncodeExpression`.
- Important symbols/configuration:
  - `ObjCTypeParamListScope` is RAII for pushing/popping Objective-C generic type parameter scope via `SemaObjC`.
  - `CurParsedObjCImpl` and `ObjCImplParsingDataRAII` manage deferred parsing of method/function bodies inside `@implementation`, default property synthesis, and late replay through `ParseLexedObjCMethodDefs`.
  - `SkipBodyInfo` + ODR checks (`ODRDiagsEmitter`, `ActOnDuplicateODRHashDefinition`) support duplicate definition merging/diagnostics for interfaces/protocols.
  - `MaybeSkipAttributes`, `MaybeParseAttributes`, `addContextSensitiveTypeNullability`, `ParseObjCPropertyAttribute`, `diagnoseRedundantPropertyNullability` handle GNU/C++11 attrs and Objective-C nullability/property metadata.
  - Parsing behavior is gated by language options such as `ObjC`, `Modules`, `DebuggerSupport`, `CPlusPlus`, `CPlusPlus11`.
- Dependencies:
  - Heavy parser/sema coupling through `Actions`, especially `Actions.ObjC()` for semantic creation/lookup/diagnostics.
  - Uses parser infrastructure like `BalancedDelimiterTracker`, `ParseScope`, `SkipUntil`, `TryConsumeToken`, `ParseTypeName`, `ParseDeclarationOrFunctionDefinition`.
  - Depends on preprocessor/token utilities (`PP`, selector table, identifier table, token lookahead) and AST types (`ObjCInterfaceDecl`, `ObjCProtocolDecl`, `ParmVarDecl`, `Expr`, `Stmt`).
- Integration role:
  - This is the boundary from token stream to semantic Objective-C AST nodes.
  - It also bridges Objective-C++ cases, especially message receiver parsing (`ParseObjCXXMessageReceiver`) and delayed parsing of method bodies that may contain C++ constructs.
  - Error recovery is embedded everywhere so malformed Objective-C syntax can still let the translation unit continue.
- Risks / tricky areas:
  - Ambiguity resolution is delicate: `<...>` may mean type parameters, type args, or protocol refs; message receivers may be class names or expressions; selector pieces can come from operator-like tokens.
  - Deferred body token caching in `StashAwayMethodOrFunctionBodyTokens` / `ParseLexedObjCMethodDefs` is stateful and easy to break with token-stream or scope changes.
  - Recovery paths often mutate tokens or skip until delimiters; regressions here can cause infinite loops or mis-synchronized parsing.
  - Nullability/property handling mixes decl-spec and declarator attributes; incorrect placement can subtly affect AST shape.
- Study notes:
  - Read in flow order: top-level directive dispatch -> container parsers -> method/property parsing -> message/literal parsing.
  - Watch how parser responsibilities stop at syntax disambiguation, then `Actions.ObjC()` resolves semantic meaning.
  - The generic/protocol disambiguation helpers (`parseObjCTypeParamListOrProtocolRefs`, `parseObjCTypeArgsOrProtocolQualifiers`) are central for modern Objective-C syntax.

## `sources/llvm-project/clang/lib/Parse/ParseOpenACC.cpp`

Purpose: implements parsing for `#pragma acc` directives and clauses, including directive-kind decoding, clause parsing, argument parsing, and associated statement/decl handoff to `SemaOpenACC`.

- Important entry points:
  - `ParseOpenACCDirective` parses the full pragma annotation after `annot_pragma_openacc`, including directive kind, optional directive-specific parens, clause list, and end annotation.
  - `ParseOpenACCDirectiveDecl` and `ParseOpenACCDirectiveStmt` attach parsed directives to declarations or statements.
  - `ParseOpenACCClauseList`, `ParseOpenACCClause`, `ParseOpenACCClauseParams` implement clause parsing and recovery.
- Important symbols/configuration:
  - Local enum `OpenACCDirectiveKindEx` extends directive decoding to partial multi-token forms (`enter`, `exit`) before canonicalizing to `OpenACCDirectiveKind`.
  - Helper decoders map tokens to enums: `getOpenACCDirectiveKind`, `getOpenACCClauseKind`, `getOpenACCAtomicKind`, `getOpenACCDefaultClauseKind`.
  - `OpenACCSpecialTokenKind` and `tryParseAndConsumeSpecialTokenKind` handle tagged mini-syntax like `devnum:`, `queues:`, `force:`, `readonly:`, `static:`, `num:`, `length:`, `dim:`.
  - Clause paren policy is centralized in `getClauseParensKind`; many parse branches depend on whether parens are required, optional, or forbidden.
  - Scope behavior for associated statements is centralized in `doesDirectiveHaveAssociatedStmt` and `getOpenACCScopeFlags`.
- Dependencies:
  - Uses `SemaOpenACC` via `Actions.OpenACC()` for semantic validation/building of directives, clauses, vars, integer expressions, routine names, and associated statements.
  - Relies on parser primitives such as `BalancedDelimiterTracker`, `ParseStatement`, `ParseAssignmentExpression`, `ParseConstantExpression`, `ParseCXXIdExpression`, tentative parsing, and annotation tokens.
  - Uses OpenACC AST/kind enums from `clang/AST/OpenACCClause.h` and `clang/Basic/OpenACCKinds.h`.
- Integration role:
  - Acts as the parser-side normalization layer from raw pragma token spellings into structured `OpenACCDirectiveParseInfo` and `OpenACCParsedClause` objects.
  - Separates directive parsing from semantic legality checks; parser mostly shapes syntax and preserves locations/arguments for `Sema`.
  - Supports both decl and stmt contexts, with special handling for `routine` because it can bind to following declarations or statements.
- Risks / tricky areas:
  - Multi-token directives and optional clause syntax are ambiguity-heavy: `enter data`, `parallel loop`, atomic subkinds, optional-paren clauses, and tagged clause arguments.
  - Recovery intentionally skips to `annot_pragma_openacc_end`; if token balancing assumptions change, a broken clause can poison the rest of the pragma.
  - Several helpers accept keywords as identifier-like tokens to improve diagnostics; this is useful but can blur normal lexer/parser expectations.
  - `routine` is context-sensitive and split across decl/stmt follow-up parsers, so regressions there can affect attachment semantics.
- Study notes:
  - Start with directive decoding helpers, then `ParseOpenACCDirective`, then clause parsing.
  - Clause parsing is table-driven by enum switches rather than grammar objects; understanding `ClauseHasRequiredParens`/`OptionalParens` makes the rest easier.
  - Variable-list and integer-expression parsing deliberately defer most semantic meaning to `SemaOpenACC`; parser code is mainly about syntax shape and recovery.
