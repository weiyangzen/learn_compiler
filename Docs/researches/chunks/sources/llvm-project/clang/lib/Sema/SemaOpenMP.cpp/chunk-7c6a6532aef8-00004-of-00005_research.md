## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large part of Clang semantic analysis for OpenMP clauses and declarations. It validates clause syntax/semantics, diagnoses OpenMP-version-specific restrictions, records data-sharing attributes in `DSAStack`, and builds AST clause nodes plus helper expressions used later by CodeGen.

Purpose and major areas:
- Data-sharing clauses: `private`, `firstprivate`, `lastprivate`, `shared`, `linear`, `copyin`, `copyprivate`, `allocate`, `nontemporal`, `inclusive`, `exclusive`.
- Reduction support: built-in reductions, user-defined `declare reduction`, `task_reduction`, `in_reduction`, `inscan`, OpenMP 6.0 private-variable reductions, array-section reductions, taskgroup reduction metadata.
- Target/data-mapping support: `map`, `to`, `from`, `use_device_ptr`, `use_device_addr`, `is_device_ptr`, `has_device_addr`, `defaultmap`, `device`, declare-target handling.
- OpenMP declarative constructs: `declare reduction`, `declare mapper`, `declare target`.
- Dependence/task clauses: `depend`, `depobj`, `detach`, `priority`, `grainsize`, `num_tasks`, `num_teams`, `thread_limit`, `dist_schedule`, `hint`.

Important symbols and helpers:
- `ActOnOpenMP*Clause` methods are parser-facing semantic builders returning `OMPClause *`.
- `DSAStack` is central state: tracks current directive, data-sharing attributes, mappable expression components, taskgroup reductions, defaultmap settings, iterator variables, required OpenMP typedefs.
- `getPrivateItem`, `buildVarDecl`, `buildDeclRefExpr`, `buildCapture`, `buildPreInits`, `buildPostUpdate` are recurring local helpers used to normalize list items and create pseudo/private variables.
- `ReductionData` accumulates parallel arrays needed to create reduction-family clause ASTs.
- `actOnOMPReductionKindClause` is the shared reduction implementation for `reduction`, `task_reduction`, and `in_reduction`.
- `MapBaseChecker` walks map-like expressions and records `OMPClauseMappableExprCommon` components while enforcing lvalue, member, array-section, pointer, and contiguity rules.
- `MappableVarListInfo` carries processed expressions, base declarations, components, and mapper refs for map/motion clauses.
- `buildDeclareReductionRef`, `buildUserDefinedMapperRef`, `argumentDependentLookup`, and `filterLookupForUDReductionAndMapper` implement reduction/mapper name resolution, including C++ ADL and dependent-context deferral.
- `findOMPDependT`, `findOMPEventHandleT`, and visible `findOMPAlloctraitT` locate OpenMP runtime typedefs by name and cache them in `DSAStack`.

Configuration/version behavior:
- Many checks branch on `getLangOpts().OpenMP`: notable gates include OpenMP 4.5 map/data-sharing conflicts, 5.0 mapper/depend/defaultmap behavior, 5.1 motion/depend modifiers, 5.2 device constants and map defaults, and OpenMP 6.0 reduction/private/defaultmap changes.
- `getLangOpts().OpenMPIsTargetDevice`, `OpenMPSimd`, `CPlusPlus`, and `HIP` affect diagnostics and lowering assumptions.
- Target/device behavior depends on current directive classification helpers such as `isOpenMPTargetExecutionDirective`, `isOpenMPWorksharingDirective`, `isOpenMPSimdDirective`, `isOpenMPTaskingDirective`.

Dependencies and integration:
- Depends heavily on Clang Sema, AST, diagnostics, lookup, type system, expression building, and OpenMP AST clause classes.
- Produces AST nodes such as `OMPFirstprivateClause`, `OMPLastprivateClause`, `OMPReductionClause`, `OMPMapClause`, `OMPDeclareReductionDecl`, and `OMPDeclareMapperDecl`.
- Helper pseudo variables like `.reduction.lhs`, `.lastprivate.src`, `.copyin.dst`, `.linear.step`, and private copies encode semantic operations for later CodeGen.
- Mappable expression component lists are stored in `DSAStack` so later clauses can detect storage overlap and clause conflicts.
- Declare-target attributes are attached to `VarDecl`, `FunctionDecl`, and `FunctionTemplateDecl`, with mutation listener notification.

Risks and edge cases:
- Many routines maintain parallel vectors; missing pushes on error paths can desynchronize clause construction if edited carelessly.
- Dependent contexts deliberately defer analysis using null placeholders or unresolved lookup expressions; eager diagnostics here could break templates.
- Array sections are complex: contiguity, whole-size vs unity-size checks, pointer bases, VLA fallback, and OpenMP-version differences are all intertwined.
- Map conflict logic is subtle because same-construct conflicts and enclosing data-environment conflicts use different rules.
- `hasUserDefinedMapper` appears to have an easily misread ambiguity check: `bool IsAmbiguous = !Paths.isAmbiguous(...)`; changes here require tests.
- Several diagnostics depend on exact directive kind and OpenMP version, so broad refactors risk regressions across old standards.
- Implicit mapper generation mutates declaration contexts and scope chains; incorrect ownership/context setup could affect lookup or serialization.
- Declare-target handling warns/errors for use-after-marking, HIP mode, `local`/`device_type` combinations, threadprivate variables, and global initializer propagation.

Study notes:
- Start with `actOnOMPReductionKindClause` for reduction semantics; it shows the general pattern: validate item, resolve operation, build pseudo variables, register DSA, then create clause data.
- Study `MapBaseChecker` with examples of `s.x`, `s.arr[0]`, `p[:n]`, `this->field`, and pointer arithmetic; this class encodes most map-expression legality.
- For target mapping, read `checkMappableExpressionList` together with `checkMapConflicts`; they form the core validation pipeline for `map`, `to`, and `from`.
- For declaration directives, compare `ActOnOpenMPDeclareReductionDirectiveStart/End` with `ActOnOpenMPDeclareMapperDirective`; both implement same-scope redeclaration checks and chained previous declarations.
- Keep CodeGen coupling in mind: many “fake” declarations and expressions exist specifically so later lowering can synthesize copies, assignments, reductions, captures, and mapper calls.
