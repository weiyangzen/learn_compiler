## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h`

This chunk defines late-file Clang AST matcher APIs for C++ declarations/expressions and OpenMP AST nodes. It is part of the public matcher DSL used by LibASTMatchers, clang-query, clang-tidy checks, and other tools that inspect Clang ASTs declaratively.

Purpose:
- Adds matchers for C++ declaration properties: `hasDefinition`, `isScoped`, `hasTrailingReturn`.
- Adds `ignoringElidableConstructorCall(...)`, a portability matcher that hides AST shape differences around elidable copy construction between C++14-and-earlier and C++17+.
- Declares and defines OpenMP-related matchers for executable directives and clauses.

Important symbols:
- `AST_MATCHER(CXXRecordDecl, hasDefinition)`: true when a class/struct/union declaration has a definition.
- `AST_MATCHER(EnumDecl, isScoped)`: true for scoped enums such as `enum class`.
- `AST_MATCHER(FunctionDecl, hasTrailingReturn)`: checks `FunctionProtoType::hasTrailingReturn()`.
- `AST_MATCHER_P(Expr, ignoringElidableConstructorCall, internal::Matcher<Expr>, InnerMatcher)`: unwraps selected `ExprWithCleanups`, `CXXConstructExpr`, and `MaterializeTemporaryExpr` nodes when the constructor call is elidable.
- `ompExecutableDirective`: dyn-cast matcher from `Stmt` to `OMPExecutableDirective`.
- `isStandaloneDirective`: checks `OMPExecutableDirective::isStandaloneDirective()`.
- `hasStructuredBlock(...)`: matches `Node.getStructuredBlock()` for non-standalone directives.
- `hasAnyClause(...)`: scans `Node.clauses()` for a matching `OMPClause`.
- `ompTargetUpdateDirective`, `ompSplitDirective`: OpenMP directive dyn-cast matchers.
- `ompCountsClause`, `ompDefaultClause`, `ompFromClause`, `ompToClause`: OpenMP clause dyn-cast matchers.
- `isNoneKind`, `isSharedKind`, `isPrivateKind`, `isFirstPrivateKind`: classify `OMPDefaultClause` via `Node.getDefaultKind()`.
- `isAllowedToContainClauseKind(OpenMPClauseKind)`: checks directive/clause validity using `llvm::omp::isAllowedClauseForDirective(...)` and the AST context OpenMP language option.

Dependencies:
- Clang AST node types: `CXXRecordDecl`, `EnumDecl`, `FunctionDecl`, `Expr`, `ExprWithCleanups`, `CXXConstructExpr`, `MaterializeTemporaryExpr`, `Stmt`, `OMPExecutableDirective`, OpenMP directive/clause subclasses.
- Clang matcher internals: `AST_MATCHER`, `AST_MATCHER_P`, `internal::Matcher`, `internal::VariadicDynCastAllOfMatcher`, `matchesFirstInPointerRange`.
- LLVM OpenMP enums/helpers: `llvm::omp::OMP_DEFAULT_*`, `llvm::omp::isAllowedClauseForDirective`.
- `Finder->getASTContext().getLangOpts().OpenMP` is used to make OpenMP clause legality version-sensitive.

Integration role:
- These matchers extend the public AST matcher vocabulary exposed by this header.
- The OpenMP matchers allow tools to inspect pragma directives and clauses without manually downcasting AST nodes.
- `ignoringElidableConstructorCall` provides cross-language-version matcher stability, especially for checks that need to match the semantic initializer expression instead of C++ standard-specific AST bookkeeping.

Risks:
- `ignoringElidableConstructorCall` only unwraps a specific outer `ExprWithCleanups` shape and explicitly notes incomplete coverage for all cleanup placements.
- `hasStructuredBlock` dereferences `Node.getStructuredBlock()` after only checking `isStandaloneDirective()`, so its correctness depends on non-standalone directives always having a structured block.
- `hasAnyClause` returns only whether any clause matches; it does not bind or expose all matching clauses unless the matcher infrastructure handles binding internally.
- OpenMP clause-kind behavior is dependent on the configured OpenMP language version in `LangOpts`.

Study notes:
- `AST_MATCHER` defines boolean predicates over one node type; `AST_MATCHER_P` adds a parameter, commonly another matcher.
- `VariadicDynCastAllOfMatcher<Base, Derived>` is the standard pattern for public matchers that both downcast and apply nested constraints.
- The examples in comments are part of the API documentation and show intended clang-query-style usage.
- This chunk ends the `clang::ast_matchers` namespace and the include guard, so it is the tail of the header.
