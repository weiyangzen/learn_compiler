## `sources/llvm-project/clang/lib/AST/ASTImporter.cpp`

Partial chunk covering AST import of C++20 concepts, statements, expressions, attributes, source locations, templates, APValue, and core `ASTImporter` bookkeeping.

**Purpose:** Implements translation of Clang AST nodes from a “from” `ASTContext` into a “to” `ASTContext`. Most visitor methods copy semantic structure by recursively importing child declarations, expressions, types, source locations, and template metadata, then constructing equivalent AST nodes in the destination context.

**Important symbols/configuration:**
- `ASTNodeImporter::Visit*`: node-specific import visitors for `Stmt`, `Expr`, concepts, many C/C++/ObjC statement and expression classes.
- `ASTImporter::Import(...)`: overloaded import entry points for `Decl`, `Stmt`, `Expr`, `Type`, `QualType`, `TypeSourceInfo`, `NestedNameSpecifier`, `TemplateName`, `SourceLocation`, `FileID`, attributes, ctor initializers, base specifiers, `APValue`.
- `GetImportedOrCreateDecl`, `MapImported`, `ImportedDecls`, `ImportedStmts`, `ImportedTypes`, `ImportedFileIDs`: identity/caching machinery preventing duplicate imports.
- `ASTImporterSharedState`, lookup table, `ImportDeclErrors`, `SavedImportPaths`: shared cross-import state, lookup acceleration, and error propagation.
- `ODRHandlingType::Conservative`: default conflict policy; `HandleNameConflict` returns `NameConflict` unless relaxed.
- Concept support includes `VisitConceptDecl`, `VisitRequiresExprBodyDecl`, `VisitImplicitConceptSpecializationDecl`, `VisitRequiresExpr`, and `VisitConceptSpecializationExpr`.

**Dependencies and integration role:**
- Depends heavily on Clang AST classes such as `Decl`, `DeclContext`, `Stmt`, `Expr`, `Type`, `Attr`, `SourceManager`, `FileManager`, `TemplateName`, `APValue`.
- Uses LLVM support types: `Expected`, `Error`, `SmallVector`, `ArrayRef`, `DenseMap`, `scope_exit`, `joinErrors`.
- Integrates with source management by recreating `FileID`s and macro expansion locations in the destination `SourceManager`.
- Integrates with semantic lookup through `ASTImporterLookupTable` when available, with fallback to `noload_lookup` and `localUncachedLookup`.
- Attribute import uses local helper classes `AttrArgImporter`, `AttrArgArrayImporter`, and `AttrImporter`.

**Behavioral notes:**
- Unsupported generic `Stmt`/`Expr` visitors emit diagnostics and return `UnsupportedConstruct`.
- Statement/expression imports generally follow a pattern: import children and locations, bail on accumulated `Error`, allocate destination node in `Importer.getToContext()`.
- After importing an `Expr`, `ASTImporter::Import(Stmt *)` copies value/object kind and dependence bitfields from the source expression.
- `ImportContext` forces definitions for records, enums, ObjC interfaces, and protocols when needed as declaration contexts.
- `Import(Decl *)` handles already-imported declarations, previous failures, partial creation rollback, attribute import, subclass notification via `Imported`, and flag updates.
- `Import(SourceLocation)` decomposes source locations and maps file IDs; `Import(FileID)` handles macro expansions, real files, builtin buffers, and fallback memory-buffer copies.

**Risks / sharp edges:**
- Many constructors require subtle side data: FP features, value category, object kind, dependence, rewritten init expressions, ADL flags, template args, cast paths, source ranges.
- Several comments mark incomplete behavior: trivial `TypeSourceInfo` import, memory buffer reuse, incomplete attribute argument handling, BlockDecl cleanup object support, APValue matrix unsupported.
- Error handling around partially created declarations is complex; comments note remaining AST references may survive failed imports.
- Lookup behavior differs depending on whether `ASTImporterLookupTable` exists; LLDB-specific fallback avoids loading external decls.
- `APValue::MemberPointer` path import appears delicate: it constructs uninitialized destination path and must preserve canonical declarations and element type tracking.
- Attribute default cloning can create invalid references if an attribute has unhandled importable payload.

**Study notes:**
- Start with `ASTImporter::Import(Decl *)`; it explains lifecycle, caching, failure propagation, and shared-state interaction.
- Then study `ASTImporter::Import(Stmt *)` and representative `Visit*` methods to understand the visitor pattern.
- For source fidelity, inspect `Import(SourceLocation)`, `Import(FileID)`, and macro expansion handling.
- For C++ templates/concepts, focus on `VisitDeclRefExpr`, unresolved expressions, `VisitRequiresExpr`, `VisitConceptSpecializationExpr`, `Import(TemplateName)`, and template argument import call sites.
- For correctness-sensitive imports, watch for fields copied outside constructors, especially expression bitfields, FP options, lookup/result-dependence flags, and rewritten/default initializer state.
