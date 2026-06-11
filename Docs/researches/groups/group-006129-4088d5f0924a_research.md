## `sources/llvm-project/clang/unittests/Tooling/DiagnosticsYamlTest.cpp`
Purpose: golden round-trip tests for `TranslationUnitDiagnostics` YAML serialization. Key symbols: helpers `makeMessage`, `makeByteRange`, `makeDiagnostic`, fixture string `YAMLContent`, and local `getFixes` flattening `StringMap<Replacements>`. Deps: `DiagnosticsYaml`, `Core/Diagnostic`, `ReplacementsYaml`, LLVM YAML I/O, gtest. Role: fixes the on-disk schema for diagnostic name/message/file offset/replacements/ranges/notes/level/build directory. Risks/study notes: string-equality makes formatting/order/escaping highly brittle; deserialization checks warnings and notes but does not assert the `Remark` entry or parse-failure paths.

## `sources/llvm-project/clang/unittests/Tooling/ExecutionTest.cpp`
Purpose: exercises tool executor creation, plugin registration, standalone execution, and all-TUs execution. Key symbols: `ASTConsumerWithResult`, `ReportResultAction`/`Factory`, stub `TestToolExecutor`, plugin registration `X`, `FixedCompilationDatabaseWithFiles`, and global `Filter` use in `AllTUsToolExecutor`. Deps: tooling execution APIs, frontend actions, compilation databases, plugin registry, gtest/gmock. Role: validates CLI executor selection, virtual file mapping, result collection API, file filtering, and multi-file execution behavior. Risks/study notes: `TestToolExecutor` returns null execution context/results so coverage is only on creation plumbing; expected result `"::/1"` documents current empty corpus/revision/unit behavior rather than a strong semantic contract.

## `sources/llvm-project/clang/unittests/Tooling/FixItTest.cpp`
Purpose: tests `fixit::getText`, `createRemoval`, and `createReplacement` across normal and macro-expanded code. Key symbols: `onlyCall` matcher helper plus repeated `FixItHint` assertions on ranges and inserted text. Deps: `FixIt.h`, AST matchers, `TestAST`, gtest. Role: locks down how fix-it utilities choose source text and spelling/expansion locations for nodes and macro arguments. Risks/study notes: many assertions depend on exact `printToString` location formatting and synthetic `input.mm` coordinates; error paths and multi-file behavior are not covered.

## `sources/llvm-project/clang/unittests/Tooling/HeaderAnalysisTest.cpp`
Purpose: validates header self-containment heuristics, `#import` detection, and IWYU pragma parsing. Key symbols: `isSelfContainedHeader`, `codeContainsImports`, `parseIWYUPragma`, and `TestInputs` with extra in-memory headers. Deps: `HeaderAnalysis.h`, preprocessor/header-search state, `TestAST`, gtest/gmock. Role: specifies what header forms count as self-contained and what comment syntax qualifies as an IWYU pragma. Risks/study notes: coverage is heuristic and small-sample; `bad.h`/`unguarded.h` represent only a couple of failure modes, so behavior outside these patterns is not demonstrated here.

## `sources/llvm-project/clang/unittests/Tooling/HeaderIncludesTest.cpp`
Purpose: large behavior suite for include insertion/removal. Key symbols: fixture `HeaderIncludesTest`, helpers `insert`/`remove`, mutable `FileName` and `IncludeStyle`, and `IncludeDirective::Import` cases. Deps: `HeaderIncludes`, clang-format include style, replacement helpers/test context, gtest. Role: defines ordering and placement rules across header guards, comments, quoted vs system headers, Google vs LLVM style, `#import`, repeated includes, and C++20 module global-fragment handling. Risks/study notes: text-golden tests are very formatting-sensitive; several `FIXME` comments explicitly mark unsettled behavior, so this file is a good map of current policy boundaries rather than a finalized design.

## `sources/llvm-project/clang/unittests/Tooling/LexicallyOrderedRecursiveASTVisitorTest.cpp`
Purpose: tests lexical-order traversal rather than purely semantic traversal. Key symbols: `LexicallyOrderedDeclVisitor`, `DummyMatchVisitor`, path construction from `TraversalStack`, and optional declaration/statement indices. Deps: `LexicallyOrderedRecursiveASTVisitor`, `TestVisitor.h`, Objective-C/C++ AST nodes. Role: verifies declarations inside implementations/categories/templates/operator-call statements are visited in source order and still route through overridden traversal hooks. Risks/study notes: expected path/index strings are tightly coupled to traversal internals; useful when changing lexical traversal code or data-recursion handling.

## `sources/llvm-project/clang/unittests/Tooling/LookupTest.cpp`
Purpose: validates `tooling::replaceNestedName` for refactoring lookups. Key symbols: `GetDeclsVisitor`, `DeclStack`, lambdas `replaceCallExpr` and `replaceTypeLoc`, and many namespace/using scenarios. Deps: `Refactoring/Lookup.h`, `TestVisitor.h`, `TypeLoc`. Role: specifies how rename/refactoring chooses the shortest unambiguous replacement qualification for functions and types. Risks/study notes: this is mostly ambiguity-resolution coverage; there is no negative diagnostics coverage, so it documents successful shortening rules more than failure semantics.

## `sources/llvm-project/clang/unittests/Tooling/QualTypeNamesTest.cpp`
Purpose: exhaustive printing-policy tests for `TypeName::getFullyQualifiedName`. Key symbols: `TypeNameVisitor`, `ExpectedQualTypeNames`, `WithGlobalNsPrefix`, and the manual `ASTUnit` template-specialization test for nested templates. Deps: `QualTypeNames.h`, `TestVisitor.h`, AST printing policy/types. Role: fixes output for namespaces, aliases, template expansions, anonymous entities, member pointers, inline namespaces, nullable qualifiers, and explicit template instantiations. Risks/study notes: expected strings are extremely formatting-sensitive; the file doubles as a catalog of tricky type-printing cases and should be read before changing printing policy defaults.

## `sources/llvm-project/clang/unittests/Tooling/RangeSelectorTest.cpp`
Purpose: contract tests for transformer `RangeSelector` primitives and parser strings. Key symbols: `TestMatch`, `matchCode`, `select`, `selectFromTrivial`, `selectFromAssorted`, `EqualsCharSourceRange`, and parsed selectors like `before`, `after`, `merge`, `name`, `callArgs`, `constructExprArgs`, `expansion`, `ifBound`. Deps: transformer range-selector/parsing/source-code APIs, AST matchers, `buildASTFromCode`, LLVM `Expected` test matchers. Role: defines selected source text and error reporting for bound-node failures, mismatched node kinds, comments, macro expansions, and token-vs-char range composition. Risks/study notes: most helpers assert exactly one AST match, so failures tend to be hard assertions; changing source-location logic will ripple through many golden text expectations.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestDeclVisitor.cpp`
Purpose: targeted RecursiveASTVisitor coverage for declarations. Key symbols: `VarDeclVisitor`, `ParmVarDeclVisitorForImplicitCode`, `NamedDeclVisitor`, and expectations around range-for vars, implicit copy parameters, template specializations, and friend recursion. Deps: `TestVisitor.h`. Role: ensures RAV reaches declarations introduced by language features and undefined specializations without infinite recursion. Risks/study notes: tests key regressions from historical mailing-list bugs; name/location formatting via `getNameForDiagnostic` is part of the asserted contract.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestPostOrderVisitor.cpp`
Purpose: verifies `shouldTraversePostOrder()` toggles visit order. Key symbols: `RecordingVisitor`, `VisitedNodes`, and visit hooks for unary/binary ops, literals, decls, records, return statements, and template parm types. Deps: `CRTPTestVisitor.h`. Role: locks in preorder vs postorder callback sequencing across mixed stmt/decl trees. Risks/study notes: order expectations are intentionally brittle; any traversal algorithm refactor should compare against this file early.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestTypeLocVisitor.cpp`
Purpose: tests RAV coverage for `TypeLoc` nodes. Key symbols: `TypeLocVisitor` and cases for base specifiers, template default arguments, compound literals, ObjC properties, invalid types, and `using enum`. Deps: `TestVisitor.h`. Role: documents which source-spelled type locations are visited even in forward-declared, incomplete, or self-referential scenarios. Risks/study notes: the invalid-type test expects `runOver` failure yet still comments on desired future subtype coverage.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/Attr.cpp`
Purpose: checks that attributes and expressions inside them participate in traversal. Key symbols: `AttrVisitor`, `VisitAttr`, `VisitGuardedByAttr`, `VisitMemberExpr`. Deps: `CRTPTestVisitor.h`. Role: ensures generic and specific attribute callbacks both fire and that attribute argument expressions are traversed. Risks/study notes: focused on thread-safety-style GNU attributes only.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/BitfieldInitializer.cpp`
Purpose: regression test that bitfield default initializers are visited. Key symbols: `BitfieldInitializerVisitor` and `VisitIntegerLiteral`. Deps: `TestVisitor.h`. Role: covers a small but easy-to-miss initializer path in declaration traversal. Risks/study notes: single literal case only.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXBoolLiteralExpr.cpp`
Purpose: confirms bool literals in class template non-type parameter defaults are visited. Key symbols: `CXXBoolLiteralExprVisitor`. Deps: `TestVisitor.h`. Role: guards template-parameter default-argument traversal. Risks/study notes: only `true` is covered.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMemberCall.cpp`
Purpose: verifies `CXXMemberCallExpr` visitation inside template instantiations/specializations. Key symbols: `CXXMemberCallVisitor` and cases for function templates, nested templates, partial specializations, and explicit specialization. Deps: `TestVisitor.h`. Role: ensures instantiated bodies still expose member-call nodes with resolved `MethodDecl`s. Risks/study notes: all tests are positive instantiation paths.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMethodDecl.cpp`
Purpose: checks defaulted method/function bodies are only traversed when implicit code is enabled. Key symbols: `CXXMethodDeclVisitor`, `VisitDeclRefExpr`, `VisitParmVarDecl`, and loops over `VisitImplCode`. Deps: `TestVisitor.h`, `clang/AST/Expr.h`. Role: documents the implicit-body policy for defaulted move assignment and defaulted comparison operator generation. Risks/study notes: important if changing synthesized-body materialization; assertions distinguish parameter visitation from body visitation.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXOperatorCallExprTraverser.cpp`
Purpose: ensures overriding `TraverseCXXOperatorCallExpr` is respected, not bypassed by data recursion. Key symbols: `CXXOperatorCallExprTraverser` and `getOperatorSpelling`. Deps: `TestVisitor.h`. Role: regression coverage for custom traverser hooks on overloaded operators. Risks/study notes: one `operator()` case, but the intent is hook dispatch, not operator taxonomy.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksBinaryOperator.cpp`
Purpose: callback-order matrix for `BinaryOperator`. Key symbols: local `RecordingVisitor` variants overriding `TraverseBinaryOperator`, `WalkUpFromStmt`, `WalkUpFromExpr`, `WalkUpFromBinaryOperator`, and helper `visitorCallbackLogEqual`. Deps: `CallbacksCommon.h`. Role: defines exact callback nesting for preorder and postorder traversal when custom traverse/walk-up hooks exist. Risks/study notes: these logs are fragile by design and act as executable documentation for RAV callback protocol.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksCallExpr.cpp`
Purpose: same callback-order coverage for `CallExpr`. Key symbols: local visitors overriding `TraverseCallExpr`, `WalkUpFromCallExpr`, and generic walk-up hooks. Deps: `CallbacksCommon.h`. Role: specifies ordering across call node, implicit cast, callee decl-ref, and arguments. Risks/study notes: useful when changing expression traversal or postorder sequencing.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksCommon.h`
Purpose: shared harness for callback-order tests. Key symbols: `ShouldTraversePostOrder`, template `RecordingVisitorBase`, `stmtToString`, `recordCallback`, and `visitorCallbackLogEqual`. Deps: `CRTPTestVisitor.h`, gtest. Role: normalizes statement rendering and indentation so per-node callback tests stay readable. Risks/study notes: `stmtToString` only special-cases a few node kinds; adding new callback suites may need more pretty-print support.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksCompoundAssignOperator.cpp`
Purpose: callback-order coverage for `CompoundAssignOperator`. Key symbols: local visitors overriding `TraverseCompoundAssignOperator` and `WalkUpFromCompoundAssignOperator`. Deps: `CallbacksCommon.h`. Role: checks that compound-assignment nodes participate in the same hook-order contract as other expressions. Risks/study notes: mirrors binary/unary suites and should stay consistent with them.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksLeaf.cpp`
Purpose: callback-order coverage for a leaf node type, `IntegerLiteral`. Key symbols: overrides for `TraverseIntegerLiteral`, `WalkUpFromIntegerLiteral`, and generic walk-up hooks. Deps: `CallbacksCommon.h`. Role: documents how leaf traversal interacts with walk-up dispatch in pre/post order. Risks/study notes: useful baseline when debugging callback reentrancy or leaf short-circuiting.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksUnaryOperator.cpp`
Purpose: callback-order coverage for `UnaryOperator`. Key symbols: overrides for `TraverseUnaryOperator` and `WalkUpFromUnaryOperator`. Deps: `CallbacksCommon.h`. Role: ensures unary-expression traversal follows the same callback sequencing model as other expression families. Risks/study notes: single `-2` case isolates ordering without extra syntax noise.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/Class.cpp`
Purpose: verifies lambda closure classes appear only as implicit `CXXRecordDecl`s. Key symbols: `ClassVisitor` and `sawOnlyImplicitLambdaClasses`. Deps: `TestVisitor.h`. Role: regression coverage for lambda class synthesis metadata. Risks/study notes: only checks implicitness, not callback order or lambda internals.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/Concept.cpp`
Purpose: broad C++20 concepts traversal coverage. Key symbols: `ConceptVisitor` counters for `ConceptSpecializationExpr`, `TypeConstraint`, `Requirement`, and `ConceptReference`, plus `VisitDeclOnlyOnce` preventing duplicate traversal through `AutoType`/`AutoTypeLoc`. Deps: `TestVisitor.h`, AST concept headers. Role: fixes which concept-related structures are traversed in implicit vs non-implicit mode and guards against repeated visits through constrained auto types. Risks/study notes: counter-based tests capture presence/counts, not exact ordering.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ConstructExpr.cpp`
Purpose: tests visitation of implicit member-initialization constructor expressions. Key symbols: `ConstructExprVisitor` and `ShouldVisitImplicitCode` toggle. Deps: `TestVisitor.h`. Role: ensures synthesized constructor calls for implicit member initialization are exposed only when implicit code is requested. Risks/study notes: depends on forcing lazy implicit-declaration instantiation via actual object use.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeclRefExpr.cpp`
Purpose: regression coverage for `DeclRefExpr` across template args, range-for, lambdas, extensions, and block captures. Key symbols: `DeclRefExprVisitor` and implicit-code toggling for lambda capture init. Deps: `TestVisitor.h`. Role: documents where references appear in the AST, including implicit capture initialization when enabled. Risks/study notes: one disabled FIXME indicates a known AST limitation around template-argument visitation in instantiations.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeductionGuide.cpp`
Purpose: tests visitation of explicit and synthesized deduction guides. Key symbols: `DeductionGuideVisitor`, `ShouldVisitTemplateInstantiations = false`, and printed `CXXDeductionGuideDecl` text. Deps: `TestVisitor.h`. Role: distinguishes user-written guides from alias-synthesized implicit guides based on implicit-code mode. Risks/study notes: expected text comes from `Decl::print`, so formatting changes can break the test.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ImplicitCtor.cpp`
Purpose: verifies implicit constructors are visited once forced into existence. Key symbols: `ImplicitCtorVisitor` filtering `Ctor->isImplicit()`. Deps: `TestVisitor.h`. Role: guards traversal of synthesized copy constructors. Risks/study notes: lazy generation means the use sites in `main` are required for coverage.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ImplicitCtorInitializer.cpp`
Purpose: checks traversal policy for implicit `CXXCtorInitializer`s. Key symbols: `CXXCtorInitializerVisitor`, `VisitedImplicitInitializer`, and overridden `TraverseConstructorInitializer`. Deps: `TestVisitor.h`. Role: demonstrates that explicit initializers are always visited and implicit base/member initializers only when implicit code is enabled. Risks/study notes: source-location matching still uses the written initializer case; implicit detection is via `!Init->isWritten()` side state.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/InitListExprPostOrder.cpp`
Purpose: verifies postorder traversal visits both syntactic and semantic `InitListExpr` forms. Key symbols: `InitListExprPostOrderVisitor` and `ILE->isSemanticForm()`. Deps: `CRTPTestVisitor.h`. Role: documents the two-node model for designated-init lists under postorder traversal. Risks/study notes: only meaningful when implicit code is visible through semantic form construction.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/InitListExprPostOrderNoQueue.cpp`
Purpose: same semantic/syntactic dual-visit test, but with an explicit `TraverseInitListExpr` override to ensure no queue-specific regression. Key symbols: `InitListExprPostOrderNoQueueVisitor`. Deps: `CRTPTestVisitor.h`. Role: verifies overriding the traverser still preserves dual visitation in postorder. Risks/study notes: this is a narrow regression harness for traversal implementation details.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/InitListExprPreOrder.cpp`
Purpose: preorder counterpart for `InitListExpr` visitation. Key symbols: `InitListExprPreOrderVisitor` with `ShouldVisitImplicitCode` toggle. Deps: `TestVisitor.h`. Role: shows syntactic form is always visited, semantic form only with implicit code. Risks/study notes: useful for understanding why designated initializer tests may seem to “duplicate” nodes.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/InitListExprPreOrderNoQueue.cpp`
Purpose: preorder dual-visit test when `TraverseInitListExpr` is explicitly overridden. Key symbols: `InitListExprPreOrderNoQueueVisitor`. Deps: `TestVisitor.h`. Role: guards against alternate traversal paths dropping one of the init-list forms. Risks/study notes: complements the postorder no-queue case.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/IntegerLiteral.cpp`
Purpose: ensures implicit default-argument expressions are traversed. Key symbols: `IntegerLiteralVisitor`. Deps: `TestVisitor.h`. Role: confirms the default value `1` is visited once at declaration and once at call use. Risks/study notes: count-based expectation is the key contract.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaDefaultCapture.cpp`
Purpose: checks source location exposure for lambda capture-defaults. Key symbols: `LambdaDefaultCaptureVisitor` and `LambdaExpr::getCaptureDefaultLoc()`. Deps: `TestVisitor.h`. Role: ensures `[=]`/`[&]` introducer metadata is traversable. Risks/study notes: only non-`LCD_None` paths are checked.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaExpr.cpp`
Purpose: tests traversal of `LambdaExpr`, its body, and optionally its implicit closure class. Key symbols: `LambdaExprVisitor`, `PendingBodies`, `PendingClasses`, and `allBodiesHaveBeenTraversed`/`allClassesHaveBeenTraversed`. Deps: `TestVisitor.h`, host triple check for fastcall support. Role: distinguishes ordinary traversal from implicit-class traversal and covers nested/top-level/attributed lambdas. Risks/study notes: good reference for lambda decomposition in the AST; one platform-specific skip avoids unsupported fastcall parsing.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaTemplateParams.cpp`
Purpose: verifies explicit lambda template parameters are visited and not marked implicit. Key symbols: `LambdaTemplateParametersVisitor` with visit hooks for type, non-type, and template-template params. Deps: `TestVisitor.h`. Role: covers C++20 generic lambdas with explicit template heads. Risks/study notes: does not inspect invented `auto` parameters.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/MemberPointerTypeLoc.cpp`
Purpose: tests `TypeLoc` traversal inside member-pointer types and a null-`ClassTInfo` crash case. Key symbols: `MemberPointerTypeLocVisitor`, `VisitTemplateTypeParmTypeLoc`, `VisitRecordTypeLoc`. Deps: `TestVisitor.h`. Role: ensures class/type components of `void(Bar::*Foo)(int)`-style syntax are reachable and that malformed input fails cleanly rather than crashing. Risks/study notes: second test is specifically defensive robustness coverage.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/NestedNameSpecifiers.cpp`
Purpose: checks traversal of nested-name-specifier locations in template specializations and variable template specializations. Key symbols: `NestedNameSpecifiersVisitor`, overridden `TraverseNestedNameSpecifierLoc`, and `VisitRecordTypeLoc`. Deps: `TestVisitor.h`. Role: ensures namespace and enclosing class qualifiers are both walked as source locations. Risks/study notes: focused on specialization syntax, not general qualifier use.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/OffsetOfExpr.cpp`
Purpose: detailed coverage for `OffsetOfExpr` component traversal. Key symbols: `OffsetOfNodeRecorder`, `Component`, `TraverseOffsetOfNode`, `VisitOffsetOfNode`, `VisitOffsetOfExpr`, and `VisitOnly` for default-dispatch verification. Deps: `TestVisitor.h`, `clang/AST/Expr.h`, `runToolOnCodeWithArgs` for `-fno-delayed-template-parsing`. Role: documents field/array/identifier component kinds, array-expression slot numbering, pointer stability against `OffsetOfExpr::getComponent`, and dependent-template behavior. Risks/study notes: this is one of the richer AST-shape tests in the set; comments explain subtle invariants worth preserving.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ParenExpr.cpp`
Purpose: regression test that `ParenExpr` is still visited during data recursion. Key symbols: `ParenExprVisitor`. Deps: `TestVisitor.h`. Role: protects a small but important expression wrapper from being skipped by optimized traversal. Risks/study notes: minimal single-case coverage.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TemplateArgumentLocTraverser.cpp`
Purpose: checks `TraverseTemplateArgumentLoc` sees default template-template arguments. Key symbols: `TemplateArgumentLocTraverser` printing the argument with the current policy. Deps: `TestVisitor.h`. Role: ensures source-located template arguments are exposed through the traverser hook, not just their semantic types. Risks/study notes: printed argument text is part of the assertion.

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TraversalScope.cpp`
Purpose: validates `ASTContext::setTraversalScope()` is honored by RAV. Key symbols: custom `Visitor`, direct AST construction via `buildASTFromCode`, and scope restriction to `Bar`. Deps: `TestVisitor.h`, `ASTUnit`. Role: shows translation-unit visitation still occurs, but named-decl traversal is limited to the selected subtree. Risks/study notes: valuable when modifying top-level traversal entry points or scope filtering.

## `sources/llvm-project/clang/unittests/Tooling/RefactoringActionRulesTest.cpp`
Purpose: tests refactoring rule composition, requirement evaluation, result dispatch, and descriptor metadata. Key symbols: `createReplacements`, `ReplaceAWithB`, `SelectionRequirement`, `ErrorRule`, `findOccurrences`, `FindOccurrences`, and `ExtractFunction::describe()`. Deps: refactoring core APIs, extract/rename support, replacement test context, LLVM errors. Role: specifies how `createRefactoringActionRule` wires requirements into source-change and symbol-occurrence rules and how diagnostics/errors propagate. Risks/study notes: YAML-string equality makes `AtomicChange` serialization brittle; note the typo `Cotnext` is local and harmless.

## `sources/llvm-project/clang/unittests/Tooling/RefactoringCallbacksTest.cpp`
Purpose: tests ASTMatcher-driven refactoring callbacks and replacement templates. Key symbols: `expectRewritten`, `ASTMatchRefactorer`, callbacks `ReplaceStmtWithText`, `ReplaceStmtWithStmt`, `ReplaceIfStmtWithItsBody`, `ReplaceNodeWithTemplate::create`, and `ExpectStringError`. Deps: `RefactoringCallbacks.h`, AST matchers, rewrite context, replacement application. Role: locks down rewrite behavior in ordinary code, called vs uncalled macros, if-body extraction, and template-substitution syntax/error messages. Risks/study notes: template-error strings are asserted verbatim, so parser wording changes will break tests even if functionality is unchanged.
