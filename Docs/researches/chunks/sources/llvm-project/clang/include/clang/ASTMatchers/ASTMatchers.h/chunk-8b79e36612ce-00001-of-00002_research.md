## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h`

**Purpose:**  
This header defines Clang’s public AST matcher DSL: composable C++ matcher factory functions used with `MatchFinder` to query declarations, statements, expressions, types, type locations, attributes, Objective-C nodes, template constructs, and C++ language features. The chunk is a partial view of the file and ends mid-definition in `cxxNewExpr(hasArraySize(...))`.

**Important symbols/configuration:**  
- `clang::ast_matchers::BoundNodes`: public wrapper over `internal::BoundNodesMap`, used by callbacks to retrieve `.bind("id")` results via `getNodeAs<T>()`.
- Top-level matcher aliases:
  - `DeclarationMatcher`, `StatementMatcher`, `TypeMatcher`, `TypeLocMatcher`, `AttrMatcher`, etc.
- Core matcher constructors:
  - `anything()`, `decl()`, `stmt()`, `expr()`, `qualType()`, `type()`, `typeLoc()`, `attr()`.
- Node-specific matchers:
  - Declaration matchers such as `functionDecl`, `varDecl`, `cxxRecordDecl`, `fieldDecl`, `namespaceDecl`, `enumDecl`, `objcMethodDecl`.
  - Statement/expression matchers such as `callExpr`, `cxxConstructExpr`, `ifStmt`, `forStmt`, `binaryOperator`, `unaryOperator`, `cxxNewExpr`, `lambdaExpr`.
  - Type matchers such as `builtinType`, `recordType`, `pointerType`, `referenceType`, `templateSpecializationType`, `autoType`.
  - TypeLoc matchers such as `pointerTypeLoc`, `referenceTypeLoc`, `templateSpecializationTypeLoc`.
- Traversal/control combinators:
  - `traverse(...)`, `has`, `hasDescendant`, `forEach`, `forEachDescendant`, `findAll`, `hasParent`, `hasAncestor`, `unless`, `anyOf`, `allOf`, `eachOf`, `optionally`.
- Binding/filter helpers:
  - `equalsBoundNode`, `declaresSameEntityAsBoundNode`, `equalsNode`.
- Matcher macros heavily define the API surface:
  - `AST_MATCHER`, `AST_MATCHER_P`, `AST_MATCHER_P2`
  - `AST_POLYMORPHIC_MATCHER`, overload variants
  - `AST_MATCHER_FUNCTION`, `AST_TYPE_TRAVERSE_MATCHER`, `AST_TYPELOC_TRAVERSE_MATCHER_DECL`
- Traversal behavior is explicitly affected by `Finder->isTraversalIgnoringImplicitNodes()`, especially for implicit constructors, default arguments, captures, constructor initializers, and defaulted bodies.

**Dependencies:**  
This header depends broadly on Clang AST headers: declarations, expressions, statements, types, type locations, Objective-C AST nodes, templates, OpenMP clauses, source management, attributes, and AST matcher internals. It also depends on LLVM support utilities including `ArrayRef`, `SmallVector`, `StringRef`, casting helpers, regex, and error handling.

Key internal dependencies include:
- `ASTMatchersInternal.h`
- `ASTMatchersMacros.h`
- `LowLevelHelpers.h`
- `internal::Matcher`
- `internal::BindableMatcher`
- `internal::DynTypedMatcher`
- `internal::VariadicDynCastAllOfMatcher`
- `internal::BoundNodesTreeBuilder`

**Integration role:**  
This is a central public API header for tools such as clang-query, clang-tidy checks, refactoring tools, static analysis utilities, and custom Clang tooling. Most functions return matcher objects that are consumed by `MatchFinder`, which traverses ASTs and invokes user callbacks with `BoundNodes`.

The header bridges high-level DSL calls like:

```cpp
functionDecl(hasName("main"), returns(asString("int")))
```

to low-level AST operations such as `FunctionDecl::getReturnType()`, `Decl::getDeclContext()`, `Expr::IgnoreParenImpCasts()`, `CXXRecordDecl::bases()`, and `SourceManager` location checks.

**Risks / sharp edges visible in chunk:**  
- Many matchers rely on pointer identity or AST ownership assumptions, e.g. `equalsNode`, `equalsBoundNode`.
- Traversal mode changes matcher behavior. Ignoring implicit nodes can suppress default arguments, implicit captures, implicit initializers, defaulted bodies, and implicit methods.
- Some matchers explicitly strip parentheses/casts while others do not, so choosing between `on`, `onImplicitObjectArgument`, `ignoringImpCasts`, `ignoringParenCasts`, and `ignoringParenImpCasts` matters.
- Template matchers distinguish written template arguments from canonical specialization arguments; `hasAnyTemplateArgumentLoc` and `hasAnyTemplateArgument` are not interchangeable.
- `hasDeclaration` on types may match sugared declarations unless desugaring matchers are used.
- `forEachDescendant` can generate many matches and the comments warn about combinatorial blow-up.
- The visible chunk includes unreachable-looking code after a `return false;` in `hasAnyTemplateArgumentLoc`; likely harmless but notable in this partial view.
- The chunk ends mid-expression in `hasArraySize`, so the final matcher implementation cannot be assessed from this prompt.

**Study notes:**  
Read this file as the user-facing DSL layer over Clang AST APIs. Most matchers are thin adapters: inspect one property on a node, run an inner matcher, and propagate bindings through `BoundNodesTreeBuilder`.

Important concepts to track:
- “Node kind” matchers narrow from base AST classes to concrete AST classes.
- “Property” matchers inspect fields or derived semantic properties.
- “Traversal” matchers walk child, descendant, parent, or ancestor relationships.
- “Polymorphic” matchers intentionally support multiple AST node types with shared semantics.
- Binding behavior is central: matchers that iterate, such as `forEach*`, may produce multiple result sets, while `has*` generally stops at the first match.
