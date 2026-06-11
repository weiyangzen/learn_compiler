## `sources/llvm-project/clang/lib/AST/ASTImporter.cpp`

**Purpose:** Implements much of Clang’s `ASTImporter`, responsible for copying AST nodes from one `ASTContext` into another while preserving semantic identity, redeclaration chains, declaration contexts, definitions, source locations, template metadata, and structural equivalence constraints. This chunk covers import machinery for many `Type`, `Decl`, template, Objective-C, and early statement/expression-related helpers.

**Important symbols and mechanisms:**
- `ASTImportError`: LLVM-style error object with `NameConflict`, `UnsupportedConstruct`, and `Unknown`.
- `ASTNodeImporter`: central visitor implementing `TypeVisitor`, `DeclVisitor`, and `StmtVisitor`; most import work is dispatched through `Visit*` methods.
- `import`, `importInto`, `importChecked`: wrappers around `ASTImporter::Import` that normalize error handling.
- `GetImportedOrCreateDecl` / `GetImportedOrCreateSpecialDecl`: required creation path for imported decls; registers source-to-destination mappings immediately and marks new declarations in shared state.
- `ImportDeclParts`, `ImportDeclContext`, `ImportDefinitionIfNeeded`: common declaration import scaffolding.
- `ImportDefinition` overloads for `RecordDecl`, `EnumDecl`, `ObjCInterfaceDecl`, and `ObjCProtocolDecl`.
- `IsStructuralMatch`: uses `StructuralEquivalenceContext` to decide whether an existing destination declaration can be reused.
- `ChildErrorHandlingStrategy`: accumulates child import errors for stricter contexts such as tags while allowing looser behavior for others.
- `FunctionDeclImportCycleDetector`: guards against recursive import loops involving function declarations, especially lambdas and auto return types.

**Dependencies:** Heavily depends on Clang AST internals: declarations, statements, expressions, types, templates, Objective-C AST nodes, source management, diagnostics, `ASTImporterSharedState`, lookup tables, and structural equivalence. LLVM dependencies include `Expected`, `Error`, `SmallVector`, `DenseMap`, `scope_exit`, and support utilities. It also relies on generated `.inc` / `.def` files for builtin, target-specific, and type visitor coverage.

**Integration role:** This file is core AST merge/import infrastructure used by tools that need to move declarations across translation units or AST contexts. The code integrates imported declarations into semantic and lexical `DeclContext`s, updates lookup tables, maps redeclaration chains, imports definitions on demand, and tries to reuse existing compatible declarations in the destination AST rather than duplicating them.

**Notable implementation details:**
- Type importing reconstructs destination `QualType`s through `ASTContext` factories, including builtin, pointer/reference, array, function, template, Objective-C, HLSL, matrix, vector, dependent, and attributed types.
- Declarations are deduplicated by lookup plus structural equivalence where possible.
- Record import preserves field order because layout depends on declaration order.
- Template import handles parameter lists, default arguments, specializations, partial specializations, written template argument locations, and instantiation metadata.
- Function import handles redeclaration chains, template specialization lookup, body import, constructor initializers, overridden methods, default/delete messages, trailing requires clauses, and simplified temporary function types to break import cycles.
- Objective-C import handles interfaces, protocols, categories, implementations, ivars, methods, properties, and property implementations with consistency checks.

**Risks and sharp edges:**
- Many paths intentionally diagnose or return `ASTImportError::NameConflict` on ODR or structural mismatch; behavior depends strongly on lookup and equivalence correctness.
- Several comments mark incomplete behavior: unsupported AST nodes, missing merge of initializer values, exception spec merging, richer conflict handling, and some Objective-C/protocol/property consistency checks.
- Import order is delicate. Some declarations are created before their full type/default/init data is imported to avoid recursion.
- Minimal import mode changes semantics, especially declaration-context population and structural-equivalence mode.
- Some failure paths can leave partially created declarations visible in the destination AST, noted by FIXME comments.
- ABI/layout relevance is high for records: field order preservation and base-class import are explicitly required for correct structure layout.

**Study notes:**
- Start with `ASTNodeImporter` helper methods before individual `Visit*` functions; most visitors follow the same pattern: import context/name/location, look up compatible existing decl, create/register new decl, then import dependent metadata.
- Pay close attention to when the code uses `addDeclToContexts` versus direct `LexicalDC->addDeclInternal`; this controls lookup visibility and lexical ordering.
- For templates, distinguish templated declarations from template declarations and from specializations; each has separate mapping and redeclaration behavior.
- For functions and variables, redeclaration-chain import is explicit: import earlier canonical redecls first, create current decl, then import later redecls.
- Treat this chunk as partial: it ends inside `VisitFunctionTemplateDecl`, so statement/expression visitor implementations and the public `ASTImporter` API methods are not visible here.
