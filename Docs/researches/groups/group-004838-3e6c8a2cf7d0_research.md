## `sources/llvm-project/clang/lib/AST/StmtOpenACC.cpp`
- Purpose: implements AST node construction for OpenACC statement/directive classes declared in `StmtOpenACC.h`, plus local helpers that classify `atomic` associated statements into OpenACC semantic forms.
- Important symbols:
  - `Create`/`CreateEmpty` pairs for each construct (`OpenACCComputeConstruct`, `OpenACCLoopConstruct`, `OpenACCDataConstruct`, `OpenACCWaitConstruct`, `OpenACCAtomicConstruct`, `OpenACCCacheConstruct`, etc.) allocate from `ASTContext` and populate trailing storage for clauses/expressions.
  - `OpenACCLoopConstruct` stores `ParentComputeConstructKind` and asserts its associated stmt is either `ForStmt`, `CXXForRangeStmt`, or `nullptr`.
  - `getBinaryAssignOpArgs`, `getUnaryOpArgs`, `getReadStmtInfo`, `getWriteStmtInfo`, `getUpdateStmtInfo`, `getCaptureStmtInfo` implement structural decomposition of atomic statements into `SingleStmtInfo` / `StmtInfo`.
  - `OpenACCAtomicConstruct::getAssociatedStmtInfo()` re-derives normalized atomic shape from the associated AST, keyed by `OpenACCAtomicKind`.
- Dependencies/configuration: uses `ASTContext` bump allocation, `ArrayRef`, LLVM trailing-objects sizing helpers, `BinaryOperator`, `UnaryOperator`, `CXXOperatorCallExpr`, `ForStmt`, `CXXForRangeStmt`, and `SourceLocation`. No external configuration logic is present here.
- Integration role: this is the AST-side construction layer that Sema/parser code can call after validating syntax/semantics. The atomic-analysis helpers preserve a normalized view of OpenACC atomic forms for later consumers such as printing, semantic queries, or codegen.
- Risks:
  - Much of the atomic logic assumes prior Sema validation; several paths dereference optionals after pattern matching without local fallback, so malformed ASTs would trip asserts or UB rather than recover.
  - `OpenACCLoopConstruct` explicitly accepts `nullptr` loops for error fidelity, so downstream consumers must tolerate incomplete nodes.
  - Correct trailing-object sizing is manual; clause/expression count mismatches would corrupt layout.
- Study notes: the most nontrivial part is the atomic decomposition logic, especially single-statement `capture` handling and postfix-vs-prefix ordering. Compare this file with the printer’s OpenACC visitors to see which stored fields are user-visible (`wait`, `atomic`, `cache`).

## `sources/llvm-project/clang/lib/AST/StmtOpenMP.cpp`
- Purpose: implements OpenMP executable-directive AST storage and constructors from `StmtOpenMP.h`, including generic child storage, loop-walk utilities, and the large family of directive-specific `Create`/`CreateEmpty` builders.
- Important symbols:
  - `OMPChildren` manages compact trailing storage for `OMPClause *` and `Stmt *`; `size`, `setClauses`, `getChildren`, and `Create*` centralize layout.
  - `OMPExecutableDirective::isStandaloneDirective()` special-cases target data-motion directives as standalone even though they carry synthetic empty structured blocks.
  - `OMPLoopBasedDirective::tryToFindNextInnerLoop`, `doForAllLoops`, and `doForAllLoopsBodies` walk canonical/perfect or imperfect loop nests and understand loop-transformation wrappers.
  - `OMPLoopDirective::getBody()` finds the innermost loop body via the generic traversal utilities.
  - Many directive constructors populate `HelperExprs` fields (`IterationVarRef`, bounds, counters, finals, distributed-loop combined fields, task-reduction refs, cancel flags, transformed stmt / preinits).
  - `OMPLoopTransformationDirective` and the canonical transformation subclasses dispatch through `StmtNodes.inc` macros to expose transformed statements and pre-init blocks.
- Dependencies/configuration: depends on `ASTContext`, LLVM OpenMP enums via `llvm::omp`, trailing-object allocation helpers, `StmtNodes.inc` macro expansion, and AST node types such as `OMPCanonicalLoop`, `OMPLoopTransformationDirective`, `ForStmt`, and `CXXForRangeStmt`.
- Integration role: this file is the main AST materialization layer for OpenMP directives. Sema can hand it validated clause lists, associated statements, and lowered helper expressions; later AST consumers get a uniform object layout regardless of directive family.
- Risks:
  - The constructor surface is repetitive and state-dense; missing one setter or using the wrong `numLoopChildren(...)` count would silently produce malformed directive nodes.
  - Loop-walk code assumes canonical loop shapes were already established; unexpected stmt kinds are handled with asserts, not recovery.
  - Transformation directives explicitly model dependent contexts where transformed loops may not yet exist; callers must interpret the `doForAllLoops` early-return behavior correctly.
- Study notes: group directives by storage pattern rather than by pragma spelling: simple executable directives, loop directives using `HelperExprs`, loop-transform directives with `TransformedStmt`/`PreInits`, and distribute/combined directives with extra combined-bound fields.

## `sources/llvm-project/clang/lib/AST/StmtPrinter.cpp`
- Purpose: defines `Stmt::printPretty`, `dumpPretty`, and JSON-print support by implementing a large `StmtPrinter` visitor for statements, expressions, OpenMP directives, and OpenACC constructs.
- Important symbols:
  - `StmtPrinter` holds `raw_ostream`, indentation state, `PrinterHelper`, `PrintingPolicy`, newline string, and optional `ASTContext`.
  - Core helpers: `PrintStmt`, `PrintControlledStmt`, `PrintRawCompoundStmt`, `PrintRawIfStmt`, `PrintCallArgs`, `PrintOMPExecutableDirective`, `PrintOpenACCClauseList`, `PrintOpenACCConstruct`.
  - `PrintFPPragmas` emits floating-point pragma state stored on `CompoundStmt`.
  - `printExprAsWritten` uses `Lexer::getSourceText` when policy requests original literal spelling.
  - OpenMP printing is mostly uniform: print pragma keyword text, then clause list via `OMPClausePrinter`, then optionally the associated stmt.
  - OpenACC printing mirrors the AST fields directly, including `wait(devnum: ... : queues: ...)`, `atomic` kind spelling, and `cache(readonly: ...)`.
- Dependencies/configuration: pulls in a broad slice of Clang AST/Basic/Lexer headers, clause printers for OpenMP/OpenACC, `PrintingPolicy`, `PrinterHelper`, `JsonFormat`, and `ASTContext`/`LangOptions` for version-sensitive or source-sensitive output.
- Integration role: this is the primary human-readable rendering path for AST nodes used by dumps, diagnostics, debug output, and JSON serialization of pretty-printed text. It is also the visible consumer of many fields populated by `StmtOpenMP.cpp` and `StmtOpenACC.cpp`.
- Risks:
  - Output is not fully round-trippable; several nodes are deliberately lossy or placeholder-based (`MSAsmStmt` FIXME, `EmbedExpr` FIXME, `ObjCAtCatchStmt` todo text, `CXXReflectExpr` hard assert).
  - Correct OpenMP spelling can depend on `Context->getLangOpts().OpenMP`; without context it falls back to `llvm::omp::FallbackVersion`.
  - Policy flags materially change output (`ConstantsAsWritten`, `SuppressImplicitBase`, `SuppressLambdaBody`, `CleanUglifiedParameters`), so printer consumers must choose policy carefully.
- Study notes: for directive research, the key bridge is that printer behavior is almost entirely structural: if a field is set in the AST constructors, it becomes visible here. The OpenMP/OpenACC visitors are concise entry points for mapping AST node classes back to pragma spellings.
