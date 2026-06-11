## `sources/llvm-project/clang/unittests/AST/DeclPrinterTest.cpp`
- Purpose: regression suite for `Decl::print()` and related pretty-printing across C, C++, and ObjC; comments explicitly mark known bad-but-pinned output with “Should be” / “WRONG”.
- Important symbols: `PrintDecl()` builds a `PrintingPolicy` with `TerseOutput=true`, `Indentation=0`, and `PrintInstantiation=false`; `PrintedDeclMatches()` wraps `PrintedNodeMatches<Decl>` and filters implicit decls.
- Dependencies/config: uses `ASTPrint.h`, AST matchers, `tooling::runToolOnCodeWithArgs`, and per-language wrappers (`CXX98`, `CXX11`, `CXX17`, `C11`, ObjC), plus flags like `-fno-delayed-template-parsing`.
- Integration/risk/study notes: broad coverage of policy knobs (`FullyQualifiedName`, `SuppressTagKeyword`, `SuppressScope`, `ConstantsAsWritten`, `CleanUglifiedParameters`, `PolishForDeclaration`, `SuppressDeclAttributes`); many assertions intentionally lock in current printer quirks such as omitted semicolons or simplified bodies.

## `sources/llvm-project/clang/unittests/AST/DeclTest.cpp`
- Purpose: focused `Decl`-level semantic tests for AST behavior, name mangling, linkage, modules/header units, template metadata, and source-range correctness.
- Important symbols: `AsmLabelAttr::Create`, `ItaniumMangleContext::mangleName`, `GlobalDecl` ctor/dtor variants, `getFormalLinkage()`, `isInExportDeclContext()`, `getNonTransparentDeclContext()`, `getTemplateArgsAsWritten()`.
- Dependencies/config: heavy use of `buildASTFromCodeWithArgs`, AST matchers, Apple/i386 target selection for label-prefix and mangling tests, and `-std=c++20` for module/header-unit coverage.
- Integration/risk/study notes: this file bridges AST declarations with ABI-sensitive behavior and module ownership rules, including implicitly declared allocation functions being attached to the explicit global module; some tests are target- and matcher-order-sensitive.

## `sources/llvm-project/clang/unittests/AST/EvaluateAsRValueTest.cpp`
- Purpose: verifies constant-evaluation entry points fail safely and stay internally consistent rather than crashing on dependent or unsupported expressions.
- Important symbols: three `DynamicRecursiveASTVisitor` subclasses check `VarDecl` initializers, implicit lvalue-to-rvalue conversion on `DeclRefExpr`, and failure on bound member-function `MemberExpr`; each is driven by a small `ASTFrontendAction`.
- Dependencies/config: uses `runToolOnCodeWithArgs` over multiple standards and optionally `-fexperimental-new-constant-interpreter`.
- Integration/risk/study notes: coverage is behavioral, not exhaustive; it mainly asserts “no crash” plus agreement between `EvaluateAsRValue()` and `isConstantInitializer()`, and explicitly expects evaluation failure for bound member functions.

## `sources/llvm-project/clang/unittests/AST/ExternalASTSourceTest.cpp`
- Purpose: regression test for `ExternalASTSource` lookup caching, specifically that a failed external visible-name lookup is not retried repeatedly.
- Important symbols: `TestFrontendAction::ExecuteAction()` injects the external source and marks the translation unit as having external visible storage; `testExternalASTSource()` manually builds a `CompilerInvocation` with a remapped in-memory file.
- Dependencies/config: uses `CompilerInstance`, `CompilerInvocation`, preprocessor remapping, and real VFS.
- Integration/risk/study notes: only the negative lookup path is covered; the custom `TestSource` counts `FindExternalVisibleDeclsByName()` calls for `j`, so this test is narrowly scoped to lookup memoization behavior.

## `sources/llvm-project/clang/unittests/AST/MatchVerifier.h`
- Purpose: reusable unit-test harness for AST matcher assertions, especially source location/range, dump, and print verification.
- Important symbols: templated `MatchVerifier<NodeType>` implements `MatchFinder::MatchCallback`; `LocationVerifier`, `RangeVerifier`, `DumpVerifier`, and `PrintVerifier` layer concrete checks on top; there is a `DynTypedNode` specialization for bound-node access.
- Dependencies/config: integrates AST matchers, `tooling::runToolOnCodeWithArgs`, `clang/Testing/CommandLineArgs.h`, and `TestLanguage.def` for automatic language/file selection.
- Integration/risk/study notes: this is shared test infrastructure for files like `SourceLocationTest.cpp`; it is stateful (`Verified`, `VerifyResult`) and only checks the bound node with id `""`, so misuse in multi-match scenarios would be easy.

## `sources/llvm-project/clang/unittests/AST/NamedDeclPrinterTest.cpp`
- Purpose: regression suite for `NamedDecl::printQualifiedName()` and `printNestedNameSpecifier()`.
- Important symbols: `PrintedNamedDeclMatches()` toggles `PrintingPolicy.SuppressUnwrittenScope`; helpers target C++98, C++11, ObjC properties, and nested-name-specifier printing; `PrintMatch` exists but is not used by the visible tests.
- Dependencies/config: `ASTPrint.h`, `PrettyPrinter`, AST matchers, `tooling`, and ObjC++ parsing flags including non-fragile ABI forcing for ivar tests.
- Integration/risk/study notes: exercises anonymous namespaces, inline namespaces, scoped/unscoped enums, ObjC class extensions, and lambda/anonymous-tag nested scopes; output is highly policy-dependent, especially around “written” vs synthesized scopes.

## `sources/llvm-project/clang/unittests/AST/ProfilingTest.cpp`
- Purpose: verifies profiling/uniquing behavior for `DeducedTemplateSpecializationType` across redeclarations.
- Important symbols: `getClassTemplateRedecls()` builds three redecls of the same template and returns noncanonical declarations; `testTypeNode()` compares `llvm::FoldingSetNodeID` before and after canonicalization.
- Dependencies/config: relies on `ASTContext::getDeducedTemplateSpecializationType()`, AST matchers, and `tooling::buildASTFromCode`.
- Integration/risk/study notes: the test proves noncanonical template names profile differently while canonical types profile identically, which matters for LLVM folding-set based interning; scope is intentionally narrow to one type-node class.

## `sources/llvm-project/clang/unittests/AST/QualTypeNamesTest.cpp`
- Purpose: checks `QualTypeNames.h` helpers on a template-template-parameter case.
- Important symbols: manual lookup of `Foo` and nested alias `type_of_interest`, extraction of `TypeAliasDecl` underlying type, and final call to `TypeName::getFullyQualifiedName(...)`.
- Dependencies/config: `buildASTFromCode`, `DeclarationName`/identifier lookup, and direct type introspection via `TemplateSpecializationType`.
- Integration/risk/study notes: the assertion expects `"T<int>"`, so the test is specifically about preserving template-parameter names in qualified-type rendering rather than resolving them to concrete declarations.

## `sources/llvm-project/clang/unittests/AST/RandstructTest.cpp`
- Purpose: validates structure field-layout randomization semantics, diagnostics, and invariants for `randomize_layout` / `no_randomize_layout`.
- Important symbols: helpers `makeAST()`, `getRecordDeclFromAST()`, `getFieldNamesFromRecord()`, `isSubsequence()`, `recordsEqual()`, and `declCount()`; `makeAST()` compares seed-string and seed-file driven randomization.
- Dependencies/config: `Randstruct.h`, `ASTUnit`, `RecordLayout`, command-line test args, temp seed-file creation, and matcher helpers from `DeclMatcher.h`.
- Integration/risk/study notes: good coverage of packed structs, flexible-array members, adjacent bitfields, unions, anonymous aggregates, and auto-randomization for function-pointer structs; visible helper bug: `recordsEqual()` looks up the RHS record in the LHS AST context, weakening the intended cross-AST comparison.

## `sources/llvm-project/clang/unittests/AST/RawCommentForDeclTest.cpp`
- Purpose: regression test for retrieving raw comments across redeclarations and definitions.
- Important symbols: `FoundComment` value type, `CollectCommentsAction`, and its `Consumer`, which enables `ParseAllComments` and records `getRawCommentForAnyRedecl()` results together with a simple definition flag.
- Dependencies/config: `ASTFrontendAction`, `DeclGroupRef`, `CompilerInstance`, and `tooling::runToolOnCode`; assertions use gMock `ElementsAre`.
- Integration/risk/study notes: only top-level `NamedDecl`s are collected, and `IsDefinition()` only special-cases `FunctionDecl` and `TagDecl`; the visible test confirms a comment attached to the defining redeclaration is found there, not on the prior prototype.

## `sources/llvm-project/clang/unittests/AST/RecursiveASTVisitorTest.cpp`
- Purpose: checks traversal ordering and nesting for selected `RecursiveASTVisitor` hooks.
- Important symbols: `ProcessASTAction` runs an injected callback; `CollectInterestingEvents` overrides `TraverseFunctionDecl`, `TraverseAttr`, `TraverseEnumDecl`, `TraverseTypedefTypeLoc`, `TraverseObjCInterfaceDecl`, `TraverseObjCProtocolDecl`, and `TraverseObjCProtocolLoc` to log start/end events.
- Dependencies/config: `tooling::runToolOnCode`, `llvm::unique_function`, gMock `ElementsAre`, and ObjC parsing via `.m` filename.
- Integration/risk/study notes: asserts that attributes are traversed inside function traversal, enum base typedefs are visited, and ObjC protocol references appear inside interface traversal; these tests are intentionally brittle to traversal-order changes.

## `sources/llvm-project/clang/unittests/AST/SizelessTypesTest.cpp`
- Purpose: validates `Type` classification APIs for sizeless and sizeless-builtin types, using AArch64 SVE builtins as the concrete corpus.
- Important symbols: `SizelessTypeTester` fixture builds an AST for `struct foo;`, then compares `Ctx.Sve*` builtin types, `VoidTy`, `PseudoObjectTy`, `FooTy`, and pointer/reference wrappers.
- Dependencies/config: target forced to `aarch64-linux-gnu`; uses `ASTUnit`, `ASTContext`, and direct type predicates `isSizelessBuiltinType()` / `isSizelessType()`.
- Integration/risk/study notes: confirms that raw SVE types are sizeless but pointers/references to them are not; coverage is target-specific and does not exercise non-SVE sizeless categories.

## `sources/llvm-project/clang/unittests/AST/SourceLocationTest.cpp`
- Purpose: large regression suite for `SourceLocation`/`SourceRange` on declarations, statements, expressions, type locs, macros, and C++20 concept-related nodes.
- Important symbols: extensive reuse of `MatchVerifier.h`, plus many custom verifier subclasses for while-parens, label-decl ranges, template angle brackets, exception-spec ranges, pointer/member-pointer stars, and concept-reference source ranges.
- Dependencies/config: AST matchers, `llvm::Annotations`, `Lexer::getAsCharRange`, and multiple language modes including C89/C99/C++11/C++20, ObjC++, and OpenCL.
- Integration/risk/study notes: this is the location/range backstop for many AST node APIs such as `getParametersSourceRange()` and `TypeLoc` token accessors; tests are intentionally exact and therefore fragile to source-normalization or macro-spelling changes.

## `sources/llvm-project/clang/unittests/AST/StmtPrinterTest.cpp`
- Purpose: regression suite for `Stmt::printPretty()` and statement pretty-print policy behavior.
- Important symbols: `StdVer` enum, `FunctionBodyMatcher()`, `PrintStmt()`, and wrappers for standard C++, MS extensions, and ObjC; tests cover literals, lambdas, user-defined literal operator templates, explicit/implicit conversions, and implicit-base suppression.
- Dependencies/config: `ASTPrint.h`, AST matchers, `tooling`, and language-specific args such as `-fms-extensions`, `-target i686-pc-win32`, and ObjC runtime flags.
- Integration/risk/study notes: complements `DeclPrinterTest.cpp` by pinning statement-form output under `PrintingPolicy` knobs like `SuppressImplicitBase`, `TerseOutput`, and `CleanUglifiedParameters`; comments explicitly record known bad output that is still being regression-tested.
