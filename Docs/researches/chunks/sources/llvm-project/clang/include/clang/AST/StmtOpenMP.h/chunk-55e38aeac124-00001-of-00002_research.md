## `sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h`

**Purpose:** Defines Clang AST statement classes for OpenMP executable directives and loop transformation directives. This chunk covers the core directive base classes, canonical loop representation, many concrete OpenMP directives, and the storage/accessor patterns used for clauses, associated statements, helper expressions, and desugared loop-transformation results. The chunk ends mid-definition of `OMPErrorDirective`, so later declarations are not visible.

**Important symbols/configuration:**

- `OMPCanonicalLoop`: wraps a canonical `ForStmt` or `CXXForRangeStmt` associated with an OpenMP loop directive. Stores four children: syntactic loop, distance captured function, loop-variable captured function, and loop-variable reference. It bridges C/C++ loop semantics to logical OpenMP iteration counters used by `OpenMPIRBuilder`.
- `OMPExecutableDirective`: base for executable directives. Stores `OpenMPDirectiveKind`, source range, and trailing `OMPChildren` storage for clauses, associated statement, and directive-specific children. Provides clause filtering helpers, associated/captured statement access, structured block/raw statement access, and standalone detection.
- `used_clauses_child_iterator` and `specific_clause_iterator`: traversal utilities over clause children and clauses of a specific type.
- `OMPLoopBasedDirective`: base for loop-associated directives. Tracks `NumAssociatedLoops` and exposes helpers for walking canonical loop nests, including imperfectly nested loops and loop transformation callbacks.
- `OMPLoopDirective`: base for loop codegen directives such as `simd`, `for`, `parallel for`, `taskloop`, `distribute`, target/teams variants, and generic loop directives. Uses fixed child offsets plus per-loop arrays for counters, private counters, inits, updates, finals, dependent counters/inits, and final conditions.
- `HelperExprs` / `DistCombinedHelperExprs`: aggregate CodeGen helper expression bundles for collapsed loops, worksharing loops, distribute-combined constructs, and non-rectangular loop support.
- `OMPLoopTransformationDirective`: non-`Stmt` mixin-like base for loop transformations, tracking generated top-level loops and exposing transformed/desugared statements.
- Transformation directive classes visible here: `OMPTileDirective`, `OMPStripeDirective`, `OMPUnrollDirective`, `OMPReverseDirective`, `OMPInterchangeDirective`, `OMPFuseDirective`, `OMPSplitDirective`. They store `PreInits` and `TransformedStmt` children.
- Concrete executable directives include parallel, sections, section, scope, single, master, critical, task/taskyield/taskwait/taskgroup, flush, depobj, ordered, atomic, target/data/update/teams variants, cancellation/cancel, dispatch, masked, metadirective, generic loop, and many combined loop directives.
- Several directives carry extra state: `HasCancel`, `TaskReductionRefExpr`, cancellation region kind, `DirName` for `critical`, atomic expression flags, dispatch target-call location, metadirective `IfStmt`, and `CanBeParallelFor`.

**Dependencies:** Includes Clang AST and OpenMP-facing headers: `ASTContext`, `Expr`, `OpenMPClause`, `Stmt`, `StmtCXX`, `OpenMPKinds`, `SourceLocation`, plus LLVM casting utilities. The code relies heavily on `StmtClass`, `OpenMPDirectiveKind`, `OMPClause`, `OMPChildren`, `CapturedStmt`, `DeclRefExpr`, `ArrayRef`, `MutableArrayRef`, `SmallVector`, and LLVM `isa`/`cast`/`dyn_cast`.

**Integration role:** This header is the AST contract between OpenMP parsing/Sema, AST serialization (`ASTStmtReader`/`ASTStmtWriter` friends), AST traversal, and code generation. Directive instances are allocated in `ASTContext` with trailing `OMPChildren` storage, so construction APIs must size child storage exactly. Loop directives expose normalized helper expressions needed by CodeGen, while canonical loop and transformation nodes preserve the mapping from source loops to OpenMP logical iteration spaces and transformed loop nests.

**Risks:**

- Many accessors depend on hard-coded child offsets. Any added child must update allocation sizes, readers/writers, setters/getters, and offset calculations consistently.
- `cast<Expr>` and `cast<CapturedStmt>` assume non-null, correctly typed storage; malformed `CreateEmpty` deserialization or missed initialization will assert or crash.
- `numLoopChildren()` and `getArraysOffset()` are central to trailing storage layout. Incorrect directive-kind classification can corrupt child indexing.
- Several classes store extra children immediately after loop helper arrays for task reduction references; off-by-one errors are likely when modifying collapsed-loop storage.
- `OMPLoopTransformationDirective` is not itself a `Stmt`, so it stores a back-pointer `Stmt *S`; classof and transformed-stmt access rely on the concrete directive object remaining valid.
- Atomic directive semantics depend on compact bitfield flags and positional expression children; swapping `POS_*` order would affect codegen behavior.
- This is a partial chunk; declarations after `OMPErrorDirective` are unavailable, as are method definitions in corresponding `.cpp` files.

**Study notes:** Read this file as a storage-layout map, not just a list of directives. Most concrete directive classes are thin wrappers around `OMPExecutableDirective::createDirective()` patterns plus directive-specific child slots. For loop support, focus first on `OMPCanonicalLoop`, `OMPLoopBasedDirective`, `OMPLoopDirective::HelperExprs`, and the offset enum in `OMPLoopDirective`; those define how OpenMP loop semantics become AST children for later CodeGen. For transformations, compare the repeated `PreInitsOffset`/`TransformedStmtOffset` pattern across tile/stripe/unroll/reverse/interchange/fuse/split.
