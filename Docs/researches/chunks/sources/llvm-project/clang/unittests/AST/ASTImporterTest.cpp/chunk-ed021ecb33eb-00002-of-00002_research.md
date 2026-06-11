## `sources/llvm-project/clang/unittests/AST/ASTImporterTest.cpp`

Partial chunk of Clang ASTImporter unit tests, focused on edge cases for importing AST nodes between translation units. The code is GoogleTest-based and heavily uses Clang AST matchers plus helper fixtures such as `ASTImporterOptionSpecificTestBase`, `ImportFunctions`, `ImportAutoFunctions`, and `ASTImporterLookupTableTest`.

Purpose: validate that `ASTImporter` preserves semantic details when importing declarations, types, source locations, attributes, templates, anonymous entities, constructors, field initializers, and lookup-table state.

Important symbols and fixtures:
- `ImportAutoFunctions`: tests auto return type import for local structs, typedefs, lambdas, statement-scoped types, template arguments, `SubstNonTypeTemplateParmExpr`, and `UnaryTransformType`.
- `ImportSourceLocations`: verifies imported `FileID` structure, include locations, normal buffers, and overwritten file buffers.
- `ImportAttributes`: helper fixture for importing attributes and checking common `Attr` metadata. Covers alignment, format, thread-safety, capability, lock-related, and `NoThrowAttr`.
- `ImportWithExternalSource`: configures minimal import and tests interaction with `ExternalASTSource`.
- `SourceWithCompletedTagList`: custom `ExternalASTSource` that records completed tags.
- `CTAD`: validates class template argument deduction guide behavior, especially typedef ownership and alias-template deduction guides.
- `ImportInjectedClassNameType`: validates injected class name type preservation across redeclarations and imports.
- `ImportTemplateParmDeclDefaultValue`: validates default template argument import, inherited default argument storage, redeclaration chains, and circular dependencies.
- Custom AST matchers include `hasIntroducerDecl`, `templateParameterCountIs`, `hasInstantiatedFromMember`, and `hasEnumConstName`.

Dependencies visible in this chunk:
- Clang AST APIs: `Decl`, `FunctionDecl`, `CXXRecordDecl`, `CXXDeductionGuideDecl`, `TemplateParameterList`, `SourceManager`, `FileManager`, `ASTContext`, `Attr`, `ExternalASTSource`.
- Clang AST matcher DSL: `functionDecl`, `cxxRecordDecl`, `typedefDecl`, `classTemplateDecl`, `enumDecl`, `usingShadowDecl`, etc.
- LLVM support utilities: `llvm::SmallVector`, `llvm::SmallVectorMemoryBuffer`, `llvm::makeIntrusiveRefCnt`, `llvm::Error`, `consumeError`.
- GoogleTest parameterized tests: `TEST_P`, `EXPECT_*`, `ASSERT_*`, `INSTANTIATE_TEST_SUITE_P`, `GTEST_ALLOW_UNINSTANTIATED_PARAMETERIZED_TEST`.

Integration role:
- This is regression coverage for `ASTImporter`, especially correctness under partial/minimal import, redeclaration merging, lookup-table maintenance, and semantic identity preservation.
- The tests exercise importer behavior through synthetic source snippets created with `getTuDecl` / `getToTuDecl`, then import selected AST nodes via `Import` or `ImportType`.
- Final `INSTANTIATE_TEST_SUITE_P` entries connect many fixtures to `DefaultTestValuesForRunOptions`, plus specialized options for fixed-point and blocks support.

Notable behavioral coverage:
- Auto function return types involving local declarations must not be eagerly resolved incorrectly during type import.
- Source buffers must preserve normal and overridden file contents after import.
- Attribute import must preserve spelling, syntax, scope/name identifiers, implicit/inherited flags, pack expansion, late parsing, and imported expression/declaration operands.
- CTAD tests check implicit, explicit, alias-template, and typedef-sensitive deduction guides.
- Constructor using-shadow declarations must preserve target constructor, nominated/constructed base classes, shadow links, and virtual-base construction flags.
- Record layout tests guard against premature or corrupted layout caching during circular imports.
- Field initializer tests cover incomplete in-class initializer state, `CXXDefaultInitExpr`, recursive initializers, and self-referential initialization.
- Anonymous enum and anonymous namespace tests check correct merging or separation depending on structural identity.
- Lookup-table tests ensure primary declaration-context changes do not corrupt lookup entries.

Risks and fragile areas:
- Several comments mark known FIXME behavior, including unsupported recursive field initialization and ambiguous anonymous empty enum merging.
- Some tests intentionally depend on import order, especially deduction guide declaration contexts.
- The tests manipulate AST internals directly in places, such as changing a lambda call operator return type to a `TypedefType`; these are valuable regressions but can be brittle against AST representation changes.
- Minimal import plus external source completion is sensitive to when definitions are forced.
- Anonymous record/enum typedef merging behavior is nuanced and partly inconsistent according to visible FIXME comments.

Study notes:
- Read these tests as importer contract documentation: many assertions encode subtle AST invariants not obvious from public APIs.
- Pay close attention to whether a test expects merging with an existing destination declaration or creation of a distinct imported declaration.
- For template-related changes, inspect default argument storage, redeclaration chains, `DeclContext`, and specialization identity, not just successful import.
- For record/class import changes, verify field import order and layout cache behavior because expression import can trigger layout computation indirectly.
