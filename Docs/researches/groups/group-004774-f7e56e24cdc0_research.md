## `sources/llvm-project/clang/include/clang/AST/Redeclarable.h`
- Purpose: shared infrastructure for declarations that participate in redeclaration chains, plus lighter-weight merging support for AST-imported non-redeclarable decls.
- Core design: `Redeclarable<decl_type>` stores a circular chain with two per-node facts: `First` points to the canonical/first decl, and `RedeclLink` encodes either previous decl, latest decl, or an uninitialized-latest state.
- Important symbols:
  - `DeclLink`: tagged wrapper over `llvm::PointerUnion` and `LazyGenerationalUpdatePtr`, with lazy completion via `ExternalASTSource::CompleteRedeclChain`.
  - `getPreviousDecl`, `getFirstDecl`, `getMostRecentDecl`, `setPreviousDecl`, and `redecl_iterator`.
  - `Mergeable<decl_type>`: separate path for module merging via `getPrimaryMergedDecl`.
  - `CanonicalDeclPtr<decl_type>` plus `DenseMapInfo` / `PointerLikeTypeTraits`: canonicalized decl pointer wrapper for maps and pointer-like containers.
- Dependencies: `ExternalASTSource`, `ASTContext`, `Decl`, LLVM pointer/tagging utilities, iterator utilities.
- Integration role: this is a central AST identity mechanism. Serialization, AST merging, incremental parsing, and external AST completion all appear in the visible friend list or link logic.
- Risks/invariants:
  - The chain is intentionally circular; invalid links can cause infinite traversal, guarded only by iterator assertions.
  - `DeclLink` overloads “first” nodes with “latest” storage, so canonical-vs-noncanonical invariants must hold exactly.
  - Low-bit pointer tagging and `reinterpret_cast` of `ASTContext` into `void *` are compact but fragile if layout/alignment assumptions change.
- Study notes: understand the temporal terms “first”, “previous”, and “latest” separately from canonical identity; the header comment is essential to reading the API correctly.

## `sources/llvm-project/clang/include/clang/AST/SYCLKernelInfo.h`
- Purpose: tiny value object carrying AST-visible metadata for a SYCL kernel.
- Important symbols:
  - `SYCLKernelInfo(CanQualType, const FunctionDecl *, const std::string &)`.
  - Accessors `getKernelNameType`, `getKernelEntryPointDecl`, `GetKernelName`.
- Stored state: canonical kernel-name type, entry-point function decl pointer, and a copied kernel name string.
- Dependencies: `CanonicalType.h`, `Decl.h`, `Type.h`; relies on AST-owned `FunctionDecl` lifetime.
- Integration role: a handoff container between AST/sema logic that identifies kernels and later consumers that need stable kernel metadata.
- Risks:
  - The API is intentionally thin; no nullability or consistency checks are enforced here.
  - `GetKernelName` uses non-LLVM naming style, so grep-based navigation should include both `getKernel...` and `GetKernelName`.

## `sources/llvm-project/clang/include/clang/AST/SelectorLocationsKind.h`
- Purpose: defines how Clang classifies Objective-C selector identifier source locations as standard or non-standard.
- Important symbols:
  - `enum SelectorLocationsKind` with `SelLoc_NonStandard`, `SelLoc_StandardNoSpace`, `SelLoc_StandardWithSpace`.
  - Overloaded `hasStandardSelectorLocs(...)` and `getStandardSelectorLoc(...)` for both call-site args (`Expr *`) and method params (`ParmVarDecl *`).
- Dependencies: `clang/Basic/LLVM.h` for `ArrayRef`; forward declarations for `Selector`, `SourceLocation`, `Expr`, `ParmVarDecl`.
- Integration role: source-preserving operations for Objective-C, especially formatting, pretty-printing, rewriting, or diagnostics that need to know whether selector pieces are where Clang expects them.
- Risks:
  - This header is declaration-only; actual positioning rules live elsewhere.
  - There are two near-identical overload families, so callers need to choose expression-vs-parameter context correctly.

## `sources/llvm-project/clang/include/clang/AST/Stmt.h`
- Purpose: primary AST statement/expression node interface and a large set of concrete statement node definitions. This file defines the storage model, traversal contract, allocation policy, and many core C/C++/GNU/MS/SEH/capture statements.
- Core architecture:
  - `Stmt` is the root, with `StmtClass` generated from `StmtNodes.inc`.
  - Allocation is forced through `ASTContext`; normal `new/delete` are blocked.
  - Node state is aggressively packed into a large union of bitfield structs keyed by `StmtClass`.
  - Traversal is standardized through `children()`, `StmtIterator`, and `llvm::iterator_range`.
- Important base APIs:
  - Introspection/printing: `getStmtClass`, `getStmtClassName`, `dump`, `printPretty`, `printJson`, `viewAST`.
  - identity/profiling: `getID`, `Profile`, `ProcessODRHash`.
  - source and control-flow helpers: `getSourceRange`, `IgnoreContainers`, `stripLabelLikeStatements`, likelihood helpers.
- Storage patterns worth tracking:
  - Many nodes use `llvm::TrailingObjects` to keep allocations compact and child layout contiguous (`CompoundStmt`, `CaseStmt`, `IfStmt`, `SwitchStmt`, `ReturnStmt`, `AttributedStmt`, etc.).
  - Several control-flow nodes store optional condition/init variables as synthesized `DeclStmt *` slots rather than raw `VarDecl *` only.
  - `children()` order is part of the ABI-like traversal contract and often drives how trailing storage is laid out.
- Concrete node families visible here:
  - Basic statements: `DeclStmt`, `NullStmt`, `CompoundStmt`, `LabelStmt`, `AttributedStmt`.
  - Control flow: `IfStmt`, `SwitchStmt`, `WhileStmt`, `DoStmt`, `ForStmt`, `GotoStmt`, `IndirectGotoStmt`, `ContinueStmt`, `BreakStmt`, `ReturnStmt`, `DeferStmt`.
  - Inline asm: `AsmStmt`, `GCCAsmStmt`, `MSAsmStmt`.
  - Windows SEH: `SEHExceptStmt`, `SEHFinallyStmt`, `SEHTryStmt`, `SEHLeaveStmt`.
  - Capture/outlining: `CapturedStmt` and nested `Capture`.
- Dependencies: broad AST and `clang/Basic` surface, plus LLVM ADTs, `Casting`, `TrailingObjects`, floating-point utilities, and source-location machinery.
- Integration role: this is one of the central AST ABI headers for the frontend. Parsing, sema, serialization, AST dumping, hashing, rewriting, and later codegen/analysis all depend on the node layouts and child traversal conventions defined here.
- Risks/invariants:
  - Bitfield packing is size-sensitive; the file has explicit `static_assert`s and many comments about not “trashing” adjacent fields.
  - Optional trailing storage must match the boolean flags exactly; many setters assert storage presence.
  - `children()` semantics differ subtly for special cases such as `if consteval`, which still stores a condition slot but skips it during traversal.
  - `reinterpret_cast<Stmt *>` / `reinterpret_cast<Expr *>` is pervasive; correctness depends on disciplined node-class use rather than type-safe storage.
- Study notes:
  - Start with `Stmt`, `DeclStmt`, `CompoundStmt`, `IfStmt`, and `SwitchStmt` to understand the general layout pattern.
  - Treat `children()` as the canonical cross-node traversal API; many LLVM utilities and visitors depend on it more than on field names.

## `sources/llvm-project/clang/include/clang/AST/StmtCXX.h`
- Purpose: C++-specific statement AST nodes layered on top of `Stmt.h`, including try/catch, range-for, MSVC-dependent existence checks, and coroutine statements.
- Important symbols:
  - Exception handling: `CXXCatchStmt`, `CXXTryStmt`.
  - Range-for: `CXXForRangeStmt`, which stores both original syntactic pieces and desugared helper statements (`Range`, `Begin`, `End`, `Cond`, `Inc`, `LoopVar`).
  - MS extension: `MSDependentExistsStmt`.
  - Coroutines: `CoroutineBodyStmt` and `CoreturnStmt`.
- Dependencies: `DeclarationName.h`, `Expr.h`, `NestedNameSpecifier.h`, `Stmt.h`.
- Integration role:
  - `CXXForRangeStmt` bridges parsed syntax and sema-desugared loop machinery.
  - `CoroutineBodyStmt` is a semantic wrapper around the user body plus synthesized promise/suspend/allocate/deallocate/return scaffolding.
- Risks:
  - `CXXForRangeStmt` is only partially desugared, so consumers must distinguish user-facing nodes from sema-generated helper nodes.
  - `CoroutineBodyStmt` packs many synthetic substatements in fixed slots; misuse of slot ordering would break later passes.
  - `CoreturnStmt` separates operand from “promise call”; analyses looking only at surface syntax can miss coroutine semantics.
- Study notes: for coroutines, read slot names in `CoroutineBodyStmt::SubStmt` as the execution model summary; it is the most information-dense part of this header.

## `sources/llvm-project/clang/include/clang/AST/StmtDataCollectors.td`
- Purpose: declarative per-node data-collection rules, likely consumed by generated AST hashing/similarity/profiling code.
- Base behavior:
  - `Stmt` contributes statement class and macro-expansion stack for begin/end locations.
  - `Expr` contributes expression type.
- Notable node-specific data:
  - Calls/hash identity: `CallExpr` adds direct callee qualified name and printed template specialization args.
  - Name references: `DeclRefExpr`, `MemberExpr`, `GotoStmt`, `LabelStmt`, `AddrLabelExpr`.
  - Literal value capture: integer, floating, string, bool, character.
  - Structure-sensitive nodes: `LambdaExpr`, `DeclStmt`, `AsmStmt`, `AttributedStmt`, `GenericSelectionExpr`, `CXXFoldExpr`.
- Dependencies visible in snippets: `data_collection::getMacroStack`, `llvm::hash_value`, `raw_string_ostream`, many `Stmt`/`Expr` APIs.
- Integration role: this file encodes what the collector considers semantically meaningful for each node class, separate from full AST structural traversal.
- Risks:
  - String-based identity (`getQualifiedNameAsString`, template-arg printing, asm string generation) can be more presentation-sensitive than pointer-based profiling.
  - The chosen features are selective; omitted fields may cause distinct nodes to hash the same if the traversal layer does not compensate.
  - Macro stack inclusion intentionally differentiates macro-generated and non-macro-generated code.
- Study notes: compare these rules with `Stmt::Profile` / `ProcessODRHash` when investigating why two ASTs are considered equal, similar, or distinct.

## `sources/llvm-project/clang/include/clang/AST/StmtGraphTraits.h`
- Purpose: LLVM graph-traits adapters that let `Stmt *` trees participate in generic graph/DFS utilities.
- Important symbols:
  - `GraphTraits<clang::Stmt *>`
  - `GraphTraits<const clang::Stmt *>`
  - `getEntryNode`, `child_begin`, `child_end`, `nodes_begin`, `nodes_end`
- Dependencies: `Stmt.h`, `llvm/ADT/DepthFirstIterator.h`, `llvm/ADT/GraphTraits.h`.
- Integration role: enables LLVM graph algorithms and AST graph views to operate directly on Clang statements through `children()`.
- Risks:
  - This treats the AST as a graph rooted at a single `Stmt *`; any node-specific child omission or ordering issue in `children()` propagates here.
  - Null roots are tolerated by returning empty child iterators, so callers may silently traverse nothing.

## `sources/llvm-project/clang/include/clang/AST/StmtIterator.h`
- Purpose: defines the iterator machinery behind `Stmt::child_iterator`, including special handling for declaration groups and variable-array-type size expressions.
- Core design:
  - `StmtIteratorBase` stores one of three modes in tagged low bits: raw `Stmt **`, declaration-group iteration, or `VariableArrayType` iteration.
  - `StmtIteratorImpl` provides forward-iterator behavior for both mutable and const variants.
- Important symbols:
  - Mode flags `StmtMode`, `SizeOfTypeVAMode`, `DeclGroupMode`.
  - `NextDecl`, `HandleDecl`, `NextVA`, `GetDeclExpr`.
  - Public wrappers `StmtIterator`, `ConstStmtIterator`, `cast_away_const`.
- Dependencies: forward declarations for `Decl`, `Stmt`, `VariableArrayType`; standard iterator headers.
- Integration role: this is the low-level adapter that lets AST nodes expose children uniformly even when the underlying storage is heterogeneous.
- Risks:
  - Tagged-pointer state is compact but non-obvious; bugs here affect every AST traversal.
  - Dereference can synthesize a statement view from a declaration or VLA type rather than simply returning stored `Stmt *`.
  - Equality depends on the raw tagged state, so misuse of mode transitions would be hard to diagnose.
- Study notes: this header explains why many AST node `children()` implementations can hand back `DeclGroupRef`-backed ranges without allocating wrapper arrays.

## `sources/llvm-project/clang/include/clang/AST/StmtObjC.h`
- Purpose: Objective-C-specific statement AST nodes for collection loops, exception handling, synchronization, throws, and autorelease pools.
- Important symbols:
  - `ObjCForCollectionStmt`
  - `ObjCAtCatchStmt`, `ObjCAtFinallyStmt`, `ObjCAtTryStmt`
  - `ObjCAtSynchronizedStmt`
  - `ObjCAtThrowStmt`
  - `ObjCAutoreleasePoolStmt`
- Storage patterns:
  - Most nodes use fixed `Stmt *` fields/arrays.
  - `ObjCAtTryStmt` uses trailing storage for try body, catch blocks, and optional finally block in source order.
- Dependencies: `Stmt.h` and LLVM compiler support macros.
- Integration role: provides the Objective-C statement surface needed by parsing/sema and by generic AST visitors via normal `children()` traversal.
- Risks:
  - `ObjCAtCatchStmt::hasEllipsis()` is encoded by `ExceptionDecl == nullptr`, so null does double duty as syntax information.
  - `ObjCAtTryStmt` packs optional finally and variable catch count into bitfields/trailing storage; slot math must stay aligned with `numTrailingStatements()`.
- Study notes: `ObjCAtTryStmt` is the main structural node here; the other ObjC statement nodes are comparatively thin wrappers around a few children and locations.

## `sources/llvm-project/clang/include/clang/AST/StmtOpenACC.h`
- Purpose: AST nodes for OpenACC statement-level constructs, with shared bases for directive kind, source range, clause storage, and optional associated statements.
- Base abstractions:
  - `OpenACCConstructStmt`: stores `OpenACCDirectiveKind`, source range, directive location, and a mutable clause list reference.
  - `OpenACCAssociatedStmtConstruct`: abstract helper for constructs that wrap a structured/associated statement.
- Concrete constructs visible:
  - Compute/loop/combined/data forms: `OpenACCComputeConstruct`, `OpenACCLoopConstruct`, `OpenACCCombinedConstruct`, `OpenACCDataConstruct`, `OpenACCHostDataConstruct`.
  - Clause-only directives: `OpenACCEnterDataConstruct`, `OpenACCExitDataConstruct`, `OpenACCInitConstruct`, `OpenACCShutdownConstruct`, `OpenACCSetConstruct`, `OpenACCUpdateConstruct`.
  - Special payload directives: `OpenACCWaitConstruct`, `OpenACCCacheConstruct`, `OpenACCAtomicConstruct`.
- Important design details:
  - Clause arrays are typically stored in `TrailingObjects` and then exposed through `setClauseList`.
  - `OpenACCLoopConstruct` records `ParentComputeConstructKind`; `Invalid` marks an orphaned loop.
  - `OpenACCWaitConstruct` stores a synthetic expression vector where slot 0 is always the optional `devnum`.
  - `OpenACCAtomicConstruct` exposes semantic decomposition helpers via `SingleStmtInfo` and `StmtInfo`.
- Dependencies: `OpenACCClause.h`, `Stmt.h`, `OpenACCKinds.h`, `SourceLocation.h`, LLVM trailing-object helpers.
- Integration role: these nodes model parsed OpenACC directives in AST form while preserving clauses, structure, and directive-kind distinctions for later semantic analysis and lowering.
- Risks:
  - Heavy reliance on trailing-storage counts and manual initialization.
  - `OpenACCWaitConstruct` has a visible constness workaround because `TrailingObjects` does not mix constness cleanly.
  - `OpenACCAssociatedStmtConstruct::classof` always returns `false`, so RTTI/classof checks must target concrete subclasses only.
- Study notes: start with the two base classes, then compare how clause-only vs associated-statement constructs specialize them; `OpenACCAtomicConstruct` is the most semantic-rich node in this header.
