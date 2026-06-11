## `sources/llvm-project/clang/unittests/AST/ASTImporterTest.cpp`

**Purpose:**  
Partial view of Clang’s ASTImporter unit test suite. It validates importing declarations, types, expressions, templates, redeclaration chains, lookup behavior, source locations, friend declarations, implicit methods, lambdas, error propagation, and language-extension AST nodes from one `ASTContext` to another.

**Important symbols/configuration:**
- Test fixtures: `ImportExpr`, `ImportType`, `ImportDecl`, `ImportFixedPointExpr`, `ImportFunctions`, `ImportFunctionTemplates`, `ImportFriendFunctions`, `ImportFriendClasses`, `ImportVariables`, `ImportClasses`, `ImportImplicitMethods`, `ErrorHandlingTest`, `ASTImporterLookupTableTest`, `LLDBLookupTest`.
- Custom importers:
  - `RedirectingImporter`: intercepts import of `shouldNotBeImported` and maps it to `realDecl`.
  - `ASTImporterWithFakeErrors`: forces error-return behavior for error-handling tests.
  - `LLDBLookupTest`: constructs `ASTImporter` without shared state to exercise regular lookup behavior.
- Custom matchers/utilities:
  - `getRecordDeclOfFriend`
  - `hasTemplateDecl`
  - `hasFieldOrder`
  - `hasTypedefForAnonDecl`
  - AST matcher aliases for nodes like `SourceLocExpr`, `ShuffleVectorExpr`, `VAArgExpr`, `BuiltinBitCastExpr`, `UsingPackDecl`, var template nodes, etc.
- Language/feature configurations:
  - `Lang_C99`, `Lang_CXX03`, `Lang_CXX11`, `Lang_CXX14`, `Lang_CXX17`, `Lang_CXX20`, `Lang_CXX23`, `Lang_OpenCL`.
  - Extra args for OpenCL pipe types: `-x cl -cl-no-stdinc -cl-std=CL2.0`.
  - Matrix type tests use `-fenable-matrix`.
  - SVE builtin tests instantiate with `-target aarch64-linux-gnu`.

**Dependencies:**
- Clang AST and matcher APIs: `ExprConcepts.h`, `RecordLayout.h`, `ASTMatchers.h`, `DeclContextInternals.h`.
- Test helpers from `ASTImporterFixtures.h`.
- GTest assertions and parameterized tests.
- LLVM support utilities such as `SmallVectorMemoryBuffer`.
- Uses `ASTImporter`, `ASTImporterSharedState`, `ASTImporterLookupTable`, `ASTImportError`, and many concrete AST node classes.

**Integration role:**  
This file is a broad regression suite for `ASTImporter`. It constructs synthetic translation units, imports selected AST nodes, and verifies that imported nodes preserve structure, semantic links, lookup visibility, redeclaration chains, source locations, default arguments, template metadata, and error state. It also tests importer-specific lookup behavior that differs from normal Clang lookup, especially for friends, hidden declarations, class template specializations, and nested/transparent contexts.

**Major covered areas in this chunk:**
- Expression import: literals, builtins, atomic expressions, labels, conditionals, designated initializers, statement expressions, concepts/requires expressions, fold expressions, type traits, pseudo-object expressions.
- Type import: atomic, `_BitInt`, dependent address spaces, vector/matrix/pipe types, using types, dependent and deduced template specializations.
- Declaration import: records, fields, functions, templates, variable templates, using declarations, friend declarations, implicit declarations, lambdas, structured bindings.
- Redeclaration and merge behavior: functions, variables, records, class templates, template specializations, friend declarations, overridden methods.
- Lookup behavior: `ASTImporterLookupTable` handling of hidden friends, forward declarations, namespaces, overloaded names, operators, enum constants, class template specializations.
- Error handling: unsupported constructs, ODR/name conflicts, partial AST creation, propagation through members/import cycles, and preservation of independent imports.
- Source fidelity: source ranges through macros, nested macros, begin locations, explicit object parameter locations.
- ABI/binary-tooling-relevant semantics: record field order, bitfields, class layout-affecting members, implicit special member functions, SVE builtin vector types, template specialization merging.

**Risks / fragile points:**
- Many tests depend on exact AST shape, declaration order, and matcher traversal mode; small Sema or AST representation changes can break tests.
- Redeclaration-chain and lookup-table tests are sensitive to hidden friend behavior and namespace/context ownership.
- Error-handling tests rely on partially created AST nodes and shared error state; cleanup paths are easy to regress.
- Source-location tests are macro-sensitive and may fail if expansion/spelling location behavior changes.
- Some tests document known limitations or FIXME areas, e.g. unsupported records in function parameter types, var template conflict not failing, and commented expectations for var template partial specialization parameter contexts.
- The chunk ends mid-test in `ImportAutoFunctions`, so later test completion and suite instantiations are not visible here.

**Study notes:**
- Read this file as a catalog of ASTImporter invariants rather than as isolated unit tests.
- Pay special attention to tests that import the same semantic entity from multiple synthetic TUs; those encode merge and ODR behavior.
- Friend declarations are a central stress case because their declaration context, lexical context, visibility, lookup behavior, and redeclaration chains intentionally diverge.
- `ASTImporterLookupTable` tests explain why importer lookup cannot rely only on normal Clang lookup.
- Error tests show the expected contract: failed imports must record errors, avoid invalid AST linkage, and not poison unrelated declarations.
