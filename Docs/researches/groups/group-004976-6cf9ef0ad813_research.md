## `sources/llvm-project/clang/lib/Sema/SemaObjCProperty.cpp`

Purpose: semantic analysis for Objective-C `@property`, `@synthesize`, and `@dynamic`. The file turns parsed property declarations into `ObjCPropertyDecl` / `ObjCPropertyImplDecl`, synthesizes accessor declarations, validates ARC/GC ownership rules, and diagnoses mismatches across interfaces, class extensions, categories, protocols, ivars, and implementations.

Important symbols/configuration:
- `getImpliedARCOwnership`, `deducePropertyOwnershipFromType`, `getOwnershipRule`, `OwnershipMask`: normalize property storage attributes into ARC lifetime expectations.
- `SemaObjC::ActOnProperty`, `CreatePropertyDecl`, `HandlePropertyInClassExtension`, `CheckObjCPropertyAttributes`: main declaration path. They derive defaults, reject illegal combinations, and materialize `ObjCPropertyDecl`.
- `SemaObjC::ActOnPropertyImplDecl`: main implementation path for `@synthesize` / `@dynamic`; resolves the backing ivar, synthesizes missing ivars in non-fragile runtimes, checks type/lifetime compatibility, and creates synthesized accessor stubs.
- `ProcessPropertyDecl`, `RedeclarePropertyAccessor`: synthesize or validate getter/setter method decls and push them into ObjC method lookup/global pools.
- `DiagnosePropertyMismatch`, `DiagnosePropertyAccessorMismatch`, `checkAtomicPropertyMismatch`, `checkARCPropertyImpl`: mismatch and ownership diagnostics.
- `DefaultSynthesizeProperties`, `DiagnoseUnimplementedProperties`, `AtomicPropertySetterGetterRules`, `DiagnoseOwningPropertyGetterSynthesis`, `diagnoseNullResettableSynthesizedSetters`: post-processing / implementation checks.
- Behavior is heavily gated by language/runtime options: `ObjCAutoRefCount`, `ObjCWeak`, `ObjCWeakRuntime`, GC mode, fragile vs non-fragile runtime, Objective-C++ (`CPlusPlus`), `PointerAuthObjcInterfaceSel`, and direct-dispatch support.

Dependencies:
- AST/decl/method/property/ivar types from `DeclObjC.h`, ObjC/C++ expr nodes from `ExprObjC.h` and `ExprCXX.h`, source/lexer/preprocessor utilities for attribute-location fix-its, and core `Sema` services such as type checking, assignment compatibility, initialization, diagnostics, API notes, and override checking.
- Integrates with protocol/superclass traversal APIs (`all_referenced_protocols`, `FindPropertyDeclaration`, `lookupInstanceVariable`, `collectPropertiesToImplement`) and AST construction APIs (`ObjCPropertyDecl::Create`, `ObjCPropertyImplDecl::Create`, `ObjCMethodDecl::Create`, `ObjCIvarDecl::Create`).

Integration role:
- This is the central semantic gate before ObjC properties become part of the AST and before codegen/autosynthesis can rely on consistent ownership, accessor signatures, ivar layout, and implementation bookkeeping.
- It also mutates declarations to restore invariants, e.g. propagating ownership or atomicity from prior declarations, defaulting ARC object properties to `strong`, or synthesizing implicit getter/setter declarations and synthesized ivars.

Risks / tricky behavior:
- Attribute normalization is intentionally lossy in places: `assign` and `unsafe_unretained` are treated equivalently by `getOwnershipRule`, and several paths overwrite user attributes to match inherited declarations.
- Class extension redeclarations are subtle: readonly-to-readwrite refinement is allowed, object types may narrow under specific ObjC pointer-conversion rules, and atomicity can be propagated implicitly.
- ARC ownership validation is spread across declaration-time and implementation-time checks; implicit ivar lifetime rewriting for private ivars in `checkARCPropertyImpl` is especially easy to miss.
- Autosynthesis logic depends on runtime mode and surrounding declarations; synthesized methods/ivars are added even after some diagnostics to suppress later cascades.
- `null_resettable`, `direct`, Objective-C++ copy/assignment synthesis, and pointer-auth handling add feature-specific branches that can affect ABI/codegen assumptions.

Study notes:
- Read in this order: `ActOnProperty` -> `CreatePropertyDecl` / `HandlePropertyInClassExtension` -> `ProcessPropertyDecl` -> `ActOnPropertyImplDecl`.
- Treat three consistency axes separately: storage ownership, atomicity, and accessor/type compatibility.
- Post-parse passes (`DefaultSynthesizeProperties`, `DiagnoseUnimplementedProperties`, `AtomicPropertySetterGetterRules`) are important; property semantics are not finished at initial declaration.

## `sources/llvm-project/clang/lib/Sema/SemaOpenACC.cpp`

Purpose: semantic analysis for OpenACC constructs that is not clause-specific. The file validates directive placement, loop-associated-statement rules, variable/reference forms, routine directives, and builds OpenACC AST nodes and helper “recipe” AST for private/firstprivate/reduction lowering.

Important symbols/configuration:
- `SemaOpenACC::AssociatedStmtRAII`: core state-management object for nested construct analysis. It snapshots/restores active compute construct info, loop clause state, reduction clause stack, collapse/tile depth tracking, and loop scheduling restrictions.
- `ActOnConstruct`, `ActOnStartStmtDirective`, `ActOnEndStmtDirective`, `ActOnAssociatedStmt`, `ActOnStartDeclDirective`, `ActOnEndDeclDirective`: top-level directive lifecycle, from evaluation context setup through AST node creation (`OpenACC*Construct::Create`, `OpenACCDeclareDecl::Create`).
- `ActOnIntExpr`, `ActOnVar`, `ActOnCacheVar`, `ActOnArraySectionExpr`, `CheckVarIsPointerType`: reusable expression validators for integer expressions, legal variable references, cache operands, and OpenACC array-section syntax.
- `ActOnForStmtBegin/End`, `ActOnRangeForStmtBegin`, `ActOnWhileStmt`, `ActOnDoStmt`, and `ForStmtBeginChecker`: enforce OpenACC loop-form requirements, especially for `loop`, `collapse`, `tile`, and non-`seq` associated loops.
- Routine handling: `ActOnRoutineName`, `CheckRoutineDecl` (named and unnamed forms), `ActOnEndRoutineDeclDirective`, `ActOnEndRoutineStmtDirective`, `CheckLastRoutineDeclNameConflict`, `ActOnVariableDeclarator`, `ActOnVariableInit`, `ActOnFunctionDeclarator`, `ActOnEndOfTranslationUnit`.
- Lowering-prep helpers: `CreatePrivateInitRecipe`, `CreateFirstPrivateInitRecipe`, `CreateReductionInitRecipe`, `CreateReductionCombinerRecipe`, plus `GenerateReductionInitRecipeExpr`.
- Behavior is gated by `LangOpts.OpenACC`; some checks also depend on C++ features (operator overloads, lambdas, record special members).

Dependencies:
- Uses OpenACC AST/decl/stmt nodes (`DeclOpenACC.h`, `StmtOpenACC.h`), OpenACC enum kinds/diagnostics, generic `Sema` services for conversions, initialization, overload resolution, special-member lookup, tentative analysis scopes, recovery expressions, and AST consumer callbacks.
- Strongly tied to AST node classes such as `OpenACCCollapseClause`, `OpenACCTileClause`, `OpenACCReductionClause`, `ArraySectionExpr`, `CXXForRangeStmt`, and attribute classes like `OpenACCRoutineDeclAttr` / `OpenACCRoutineAnnotAttr`.

Integration role:
- This file is the semantic coordinator between parsed OpenACC syntax and the Clang AST. It records temporary state while parsing associated statements, emits OpenACC-specific diagnostics early, attaches routine metadata to declarations, and constructs helper AST recipes that later lowering/codegen can consume for privatization and reductions.
- It also notifies the `ASTConsumer` at end of translation unit through `HandleOpenACCRoutineReference`, so routine references survive beyond local semantic analysis.

Risks / tricky behavior:
- State is highly RAII-driven; correctness depends on `AssociatedStmtRAII` restoring and selectively preserving the right pieces of loop/compute context.
- Template-instantiation suppression is selective. Many checks intentionally skip or defer diagnostics for dependent expressions to avoid duplicate errors; this means behavior differs between first parse and instantiation.
- Loop validation is stricter than generic C/C++ loop parsing: collapse/tile depth, intervening code, monotonic increments, allowed loop-variable categories, and kernels/gang nesting all interact.
- `ActOnArraySectionExpr` performs partial recovery by manufacturing `RecoveryExpr`s and dummy lengths; callers must tolerate partially-invalid but structurally present AST.
- Reduction recipe generation is ambitious: it synthesizes initializer expressions and combiner operations, including field-wise fallback for records. Pointer reductions are intentionally left unresolved in init generation, so downstream codegen must handle missing recipes.
- Routine handling mixes attrs and standalone decl nodes. Bind-clause conflict rules, “magic static” tracking, and named vs unnamed routine forms can be easy to break if surrounding declaration flow changes.

Study notes:
- Read the file in three layers: directive lifecycle, loop/variable validation, then routine/reduction-recipe support.
- The `ForStmtBeginChecker` logic is the core of OpenACC loop legality; track how `LoopWithoutSeqInfo`, `CollapseInfo`, and `TileInfo` are updated and consumed.
- For lowering-related work, focus on `Create*Recipe` helpers: they encode what semantic guarantees codegen can expect for private/firstprivate/reduction initialization and combining.
