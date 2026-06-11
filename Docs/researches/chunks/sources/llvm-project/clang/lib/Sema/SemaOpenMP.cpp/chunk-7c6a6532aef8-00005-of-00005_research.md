## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk is the semantic-analysis layer for a broad set of OpenMP clauses and OpenMP-specific expression forms. It validates parsed inputs, emits diagnostics, records side effects in the OpenMP data-sharing stack, and constructs the corresponding Clang AST nodes such as `OMPUsesAllocatorsClause`, `OMPAffinityClause`, `OMPDoacrossClause`, `ArraySectionExpr`, `OMPArrayShapingExpr`, and `OMPIteratorExpr`.

Important symbols and behavior:
- `ActOnOpenMPUsesAllocatorClause(...)` enforces OpenMP allocator rules:
  - Requires `omp_allocator_handle_t` via `findOMPAllocatorHandleT(...)`.
  - Requires `omp_alloctrait_t` when traits are present via `findOMPAlloctraitT(...)`.
  - Distinguishes predefined allocators from user-defined ones with `getAllocatorKind(...)` and `OMPAllocateDeclAttr::AllocatorTypeTy`.
  - Requires non-predefined allocators to be non-const lvalues when traits are specified, rejects predefined allocators with traits, and records accepted decls in `DSAStack->addUsesAllocatorsDecl(...)`.
- `ActOnOpenMPAffinityClause(...)` normalizes locator expressions to addressable lvalues / array items, using tentative unary `&` formation to test addressability.
- `ActOnOpenMPBindClause(...)`, `ActOnOpenMPXAttributeClause(...)`, `ActOnOpenMPXBareClause(...)`, `ActOnOpenMPHoldsClause(...)`, `ActOnOpenMPDirectivePresenceClause(...)`, and `ActOnOpenMPNullaryAssumptionClause(...)` are mostly thin AST constructors with enum validation where needed.
- `ActOnOpenMPXDynCGroupMemClause(...)` and `ActOnOpenMPDynGroupprivateClause(...)` validate integer expressions, optionally capture them for enclosing OpenMP regions with `tryBuildCapture(...)` and `buildPreInits(...)`, and attach helper pre-init statements.
- `ActOnOpenMPDoacrossClause(...)` validates allowed `source`/`sink` modifiers for `ordered`, delegates common dependence parsing to `ProcessOpenMPDoacrossClauseCommon(...)`, and registers the dependency with the parent ordered region.
- `ActOnOMPArraySectionExpr(...)` implements OpenMP array-section semantics:
  - Handles placeholder expressions and dependent forms.
  - Requires pointer/array bases, integral lower/length/stride, complete non-function element type, non-negative length, positive stride, and OpenMP-version-sensitive length rules.
  - Produces `ArraySectionExpr` with either dependent or `Context.ArraySectionTy` type.
- `ActOnOMPArrayShapingExpr(...)` requires a pointer base to complete pointee type and positive integral dimensions, then constructs `OMPArrayShapingExpr`.
- `ActOnOMPIteratorExpr(...)` builds iterator variable declarations, checks type restrictions (integral or pointer, non-const), converts begin/end, validates nonzero integral step, and synthesizes helper expressions for loop cardinality and iterator-update logic in non-dependent contexts.
- `checkOMPAssumeAttr(...)` and `handleOMPAssumeAttr(...)` validate `omp::assume` strings against `llvm::getKnownAssumptionStrings()` and emit typo suggestions via edit distance.

Dependencies and integration role:
- Core dependencies are `ASTContext`, `SemaRef`, Clang AST node factories/constructors, diagnostics (`diag::...`), OpenMP clause enums, and the OpenMP data-sharing stack `DSAStack`.
- This code sits between parser output and finalized AST. Its decisions affect later code generation by determining which OpenMP clauses/expressions are legal, how they are represented, and which declarations/expressions are captured or tracked for mapping/allocation behavior.

Risks and edge observations visible in this chunk:
- `ActOnOpenMPUsesAllocatorClause(...)` continues after per-entry errors and still creates a clause from surviving entries; downstream code must tolerate partially dropped inputs.
- Both `ompx_dyn_cgroup_mem` and `dyn_groupprivate` comments say “positive integer,” but the visible call is `isNonNegativeIntegerValue(..., StrictlyPositive=false)`, so this chunk appears to allow zero unless that helper enforces stricter rules indirectly.
- Iterator helper math is synthesized from generic builtin ops; there is no explicit overflow handling in this chunk, so behavior relies on normal Clang expression semantics.
- Some diagnostics are reused for multiple failure modes, e.g. const-qualified iterator types report through `err_omp_iterator_not_integral_or_pointer`, which may obscure the precise reason.

Study notes:
- To follow the full dataflow, the next useful files are the AST clause/expression definitions and the `DSAStack` implementation referenced here.
- Diagnostics matter heavily in this area; matching `diag::err_omp_*` IDs to their definitions will clarify intended user-facing semantics.
- The OpenMP version gates in this chunk (`getLangOpts().OpenMP < 52`, `< 60`) are worth tracking because behavior changes are encoded directly in Sema rather than isolated in a policy layer.
