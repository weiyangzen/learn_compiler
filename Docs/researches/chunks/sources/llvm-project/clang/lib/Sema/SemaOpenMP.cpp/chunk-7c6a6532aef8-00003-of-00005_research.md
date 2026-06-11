## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements Clang semantic actions for many OpenMP executable directives and clauses. It validates directive bodies/clauses, emits diagnostics, builds helper AST for OpenMP loop transformations, and creates final `OMP*Directive` / `OMP*Clause` AST nodes.

Important directive handlers include `ActOnOpenMPAtomicDirective` tail logic for `read`, `write`, `update`, `capture`, and `compare`; target-family actions such as `ActOnOpenMPTargetDirective`, `ActOnOpenMPTargetDataDirective`, `ActOnOpenMPTargetTeams*`; taskloop/distribute/teams variants; and transformation directives `tile`, `stripe`, `unroll`, `reverse`, `split`, `interchange`, and `fuse`.

Key helpers/configuration:
- `hasClauses`, `isClauseMappable`, `checkNumExprsInClause`, `checkReductionClauseWithNogroup` enforce directive-level restrictions.
- `checkTransformableLoopNest`, `checkTransformableLoopSequence`, `analyzeLoopSequence`, `NestedLoopCounterVisitor`, `updatePreInits`, `addLoopPreInits`, `collectLoopStmts`, `makeFloorIVRef` support OpenMP 6.0 loop transformation analysis and AST rewriting.
- `getOpenMPCaptureRegionForClause` maps clause expression evaluation to the correct OpenMP capture region for combined directives.
- `PerformOpenMPImplicitIntegerConversion`, `isNonNegativeIntegerValue`, and `VerifyPositiveIntegerConstantInClause` centralize integer/constant validation.
- Clause builders dispatch through `ActOnOpenMPSingleExprClause`, `ActOnOpenMPSimpleClause`, `ActOnOpenMPSingleExprWithArgClause`, `ActOnOpenMPVarListClause`, and specialized methods for `if`, `final`, `num_threads`, `sizes`, `counts`, `permutation`, `default`, `schedule`, `interop`, etc.

Dependencies are Clang AST/Sema infrastructure: `Stmt`, `Expr`, `ForStmt`, `CXXForRangeStmt`, `CompoundStmt`, `DeclStmt`, `VarDecl`, `CapturedStmt`, `OMPClause`, `OMPExecutableDirective`, `OMPLoopBasedDirective::HelperExprs`, `DSAStack`, `ASTContext`, `Scope`, diagnostics in `diag::*`, and LLVM utilities such as `SmallVector`, `ArrayRef`, `BitVector`, `APSInt`, `FoldingSetNodeID`, `Twine`, and range helpers.

Integration role: this is the semantic bridge between parsed OpenMP syntax and Clang’s OpenMP AST. It rejects invalid OpenMP constructs early, records data-sharing/capture state in `DSAStack`, builds normalized loop helper expressions through `checkOpenMPLoop`, and sometimes constructs transformed ASTs that later codegen or nested directives can consume.

Major risks and complexity:
- Loop transformation code must avoid AST node reuse; many lambdas clone expressions via `CaptureVars` for this reason.
- Dependent template contexts are handled by delaying transformations and returning directives with null transformed statements/preinits; later instantiation must revisit validity.
- Transformation directives manually synthesize loops, induction variables, preinits, conditional expressions, and counter updates. Bugs here can change iteration counts, ordering, or range-for semantics.
- `fuse`, `split`, and `looprange` handling is especially stateful: it tracks selected loop ranges, helper variables, transformation preinits, and generated top-level loop counts.
- Clause capture-region selection is subtle for combined directives; wrong capture placement can affect evaluation timing and codegen.
- Several OpenMP-version gates are visible, especially OpenMP 5.0/5.1/5.2/6.0 behavior, plus extension clauses like `ompx_bare`.

Study notes:
- Start with `checkOpenMPLoop` call sites: most loop directives validate canonical loops, fill `HelperExprs`, then optionally call `finishLinearClauses` and SIMD clause checks.
- For transformation directives, compare the comments showing generated loop shapes with the constructed `ForStmt`/`CompoundStmt` nodes.
- For clause semantics, follow the dispatch methods first, then specialized builders.
- Diagnostics are intentionally paired with source ranges and notes; preserving precise locations is part of the semantic contract.
