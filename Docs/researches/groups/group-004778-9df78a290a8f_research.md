## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LiveVariables.h`
- Purpose: declares Clang source-CFG live-variable analysis as a `ManagedAnalysis`, exposing block-level and statement-level liveness queries plus debug dumping.
- Important symbols: `LiveVariables::LivenessValues` stores immutable sets of live `Expr`, `VarDecl`, and `BindingDecl`; `Observer` supports per-statement callbacks during `runOnAllBlocks`; `computeLiveness(..., killAtAssign)` is the core factory, with `RelaxedLiveVariables` flipping that policy.
- Dependencies/integration: depends on `AnalysisDeclContext`, CFG types, AST decl/expr types, and LLVM `ImmutableSet`; acquired lazily through `AnalysisDeclContext::getAnalysis`.
- Risks/study notes: the API is intentionally opaque via `void *impl`; `isLive(const Stmt*, ...)` only works when statement-level data has been recorded and only for block-level expressions; the `killAtAssign` switch materially changes semantics and is the main knob to track.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/PostOrderCFGView.h`
- Purpose: provides a post-order traversal view over `CFGBlock`s for analyses that want stable reverse-topological processing.
- Important symbols: `PostOrderCFGView` stores `Blocks` plus a `DenseMap` block-to-order index; `CFGBlockSet` is a `BitVector`-backed visited set keyed by block ID; `BlockOrderCompare` orders blocks by recorded post-order.
- Dependencies/integration: built from `AnalysisDeclContext` and `CFG`; used by higher-level analyses such as thread-safety helpers that need one-pass CFG walks.
- Risks/study notes: correctness assumes `CFGBlock::getBlockID()` is dense and stable; `begin()/end()` intentionally use reverse iterators over the stored vector, so consumers should not assume storage order equals exposed iteration order.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ReachableCode.h`
- Purpose: declares a flow-sensitive, path-insensitive unreachable-code analysis API.
- Important symbols: `UnreachableKind` classifies unreachable regions (`Return`, `Break`, loop increment, other); `Callback::HandleUnreachable(...)` is the reporting hook; `ScanReachableFromBlock` marks CFG reachability into an `llvm::BitVector`; `FindUnreachableCode` runs the analysis for an `AnalysisDeclContext`.
- Dependencies/integration: ties CFG reachability to `Preprocessor` and source ranges so diagnostics can be source-aware.
- Risks/study notes: the header explicitly says path-insensitive, so diagnostics are based on CFG reachability rather than precise feasibility.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafety.h`
- Purpose: public interface for Clang’s intra-procedural thread-safety analysis and its diagnostics.
- Important symbols: enums model protected operations, lock kinds, access kinds, and inconsistency categories; `ThreadSafetyHandler` is the extensible diagnostic sink; `runThreadSafetyAnalysis(...)` executes the checker; `threadSafetyCleanup(...)` releases cached `BeforeSet` state; `getLockKindFromAccessKind` maps read/write intent to required lock strength.
- Dependencies/integration: analysis is driven from an `AnalysisDeclContext`; diagnostics reference AST declarations and `SourceLocation`s.
- Risks/study notes: handler surface is large and policy-heavy; callers must manage the `BeforeSet **` cache lifecycle correctly if they reuse analysis state.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyCommon.h`
- Purpose: shared infrastructure for thread-safety analysis, especially CFG walking, capability-expression handling, and lowering Clang AST/CFG into TIL/SSA form.
- Important symbols: `sx::*` wraps `til::SExpr` equality/matching/stringification; `CFGVisitor`/`CFGWalker` define a templated CFG traversal protocol with explicit back-edge handling; `CapabilityExpr` packs a TIL expression plus negative/reentrant flags; `SExprBuilder` translates AST nodes, substitutes call contexts, and constructs a `til::SCFG` with SSA maps and phi handling.
- Dependencies/integration: depends on `PostOrderCFGView`, `CFG`, `AnalysisDeclContext`, and the full TIL/traversal/util stack; `CFGWalker::init` obtains CFG and analysis views from `AnalysisDeclContext`.
- Risks/study notes: this file is marked “UNDER CONSTRUCTION”; it relies on arena allocation and many raw pointers; `CapabilityExprMode` is a documented accuracy hack; recursive local-variable lookup is guarded manually by `VarsBeingTranslated`, which is a hotspot for subtle translation bugs.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyLogical.h`
- Purpose: defines a small logical-expression layer used for reasoning about capability facts, with TIL expressions as leaves.
- Important symbols: `LExpr` base class with `Opcode`; `Terminal`, `And`, `Or`, `Not` node types; free `implies(LHS, RHS)` plus the convenience member `LExpr::implies`.
- Dependencies/integration: depends only on `ThreadSafetyTIL.h`; intended as a fact-checking layer over TIL capability expressions.
- Risks/study notes: ownership/allocation strategy is not expressed here; implication logic lives out-of-line, so this header mainly defines the shape of the logical IR.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyOps.def`
- Purpose: X-macro opcode list for the thread-safety typed intermediate language.
- Important symbols: defines the ordered opcode inventory used to generate `TIL_Opcode` enums, traversal dispatch, and pretty-printing cases.
- Dependencies/integration: included by `ThreadSafetyTIL.h` and `ThreadSafetyTraverse.h`; covers core terms, CFG/SSA terms, terminators, and pseudo-terms.
- Risks/study notes: order matters because other code derives enum ranges such as `COP_Min`/`COP_Max` and generates switch arms from this file.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyTIL.h`
- Purpose: declares the thread-safety Typed Intermediate Language: a compact expression/CFG/SSA IR used to compare and manipulate capability-related expressions.
- Important symbols: `SExpr` is the arena-allocated base with opcode, instruction ID, and owning block; node families cover literals, variables, functions, applications, projections, memory ops, arithmetic ops, casts, pseudo-terms, and CFG terms (`SCFG`, `BasicBlock`, `Phi`, `Goto`, `Branch`, `Return`); `ValueType` models primitive literal kinds; canonicalization helpers are declared at the end.
- Dependencies/integration: depends on `ThreadSafetyUtil.h` for arena/array utilities and on Clang AST types for source-level attachment (`ValueDecl`, `CallExpr`, `Stmt`); traversal/comparison behavior is supplied by `ThreadSafetyTraverse.h`.
- Risks/study notes: the file is explicitly experimental; many nodes encode metadata in `Flags`; several comparisons for CFG structures are still TODO; visible bug risk: `Alloc::classof` checks `COP_Call` rather than `COP_Alloc`, which would misclassify nodes if used as shown.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyTraverse.h`
- Purpose: generic CRTP traversal, rewriting, comparison, and pretty-printing framework for TIL.
- Important symbols: `Traversal<Self,R>` dispatches by opcode using `ThreadSafetyOps.def`; `SimpleReducerBase`, `CopyReducerBase`, and `VisitReducerBase` define traversal result/context conventions; `VisitReducer` provides default boolean-fold behavior; `Comparator`, `EqualsComparator`, and `MatchComparator` implement equality and wildcard matching; `PrettyPrinter`/`StdPrinter` render TIL back to text.
- Dependencies/integration: tightly coupled to TIL node APIs and the opcode X-macro list; used by thread-safety utilities for equality checks and diagnostics.
- Risks/study notes: alpha-renaming is still TODO in comparators; wildcard matching is intentionally permissive; some default reducer signatures in the header visibly look inconsistent (`reduceLiteralPtr`, `reduceArrayIndex`, `reduceArrayAdd`), so template instantiation behavior deserves scrutiny.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyUtil.h`
- Purpose: low-level storage utilities for TIL and thread-safety analysis.
- Important symbols: `MemRegionRef` wraps `llvm::BumpPtrAllocator`; a placement `operator new` allocates into that arena; `SimpleArray<T>` is a bump-allocated fixed-capacity container with manual reserve/growth helpers; `CopyOnWriteVector<T>` provides shared-read / unique-write vector semantics; `getSourceLiteralString` is declared as a utility.
- Dependencies/integration: used throughout TIL, SSA construction, and traversal support; also exposes `std::ostream << StringRef`.
- Risks/study notes: `SimpleArray` uses `memcpy`, so it assumes trivially copyable element behavior; `reserveCheck`’s visible condition (`Size + N < Capacity`) looks inverted for a growth test and is worth verifying in implementation/tests.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/UninitializedValues.h`
- Purpose: public API for uninitialized-value analysis diagnostics.
- Important symbols: `UninitUse` records the using `Expr`, branch-sensitive evidence, const-ref/const-ptr flavor, and a `Kind` classification (`Maybe`, `Sometimes`, `AfterDecl`, `AfterCall`, `Always`); `UninitVariablesHandler` is the reporting interface; `runUninitializedVariablesAnalysis(...)` is the entry point; `UninitVariablesAnalysisStats` exposes coarse counters.
- Dependencies/integration: driven by `DeclContext`, `CFG`, and `AnalysisDeclContext`; handlers consume `VarDecl` plus structured evidence.
- Risks/study notes: `getKind()` is precedence-based over several flags, so callers should rely on it instead of reconstructing state manually.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsage.h`
- Purpose: API for analyzing raw-pointer buffer usage and proposing safer C++ replacements.
- Important symbols: `VariableGroupsManager` defines “fix together” variable groups; `FixitStrategy` maps variables to target replacement kinds (`Span`, `Iterator`, `Array`, `Vector`, or `Wontfix`); `UnsafeBufferUsageHandler` is the main callback surface for unsafe operations, libc calls, grouped fixes, and suppression decisions; `checkUnsafeBufferUsage(...)` runs the analysis; `internal::anyConflict` and `matchUnsafePointers` expose helper/test hooks.
- Dependencies/integration: depends on AST declarations/statements/typed nodes plus `FixItHint`; suppression and attribute-text queries are delegated back to the consumer.
- Risks/study notes: grouped fixits imply cross-variable consistency constraints; debug-note plumbing exists only under `#ifndef NDEBUG`; callers that emit suggestions should use conflict checking because fixits are intentionally large and composite.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsageGadgets.def`
- Purpose: X-macro inventory of “gadgets” recognized by unsafe-buffer analysis.
- Important symbols: separates `WARNING_GADGET`, `WARNING_OPTIONAL_GADGET`, and `FIXABLE_GADGET`; enumerates concrete pointer/buffer usage patterns such as arithmetic, array subscripting, libc calls, dereference, pointer init, and pointer-to-pointer assignment.
- Dependencies/integration: intended for repeated inclusion with different macro definitions to generate enums/registries/dispatch tables elsewhere.
- Risks/study notes: names are the stable contract between matcher logic and reporting/fix generation; optional warning gadgets imply per-flag enablement elsewhere.

## `sources/llvm-project/clang/include/clang/Analysis/AnalysisDeclContext.h`
- Purpose: central context object for per-declaration analysis state, CFG construction, managed analyses, synthesized bodies, and location-stack modeling.
- Important symbols: `ManagedAnalysis` defines the tag/create protocol for lazily cached analyses; `AnalysisDeclContext` owns CFGs, `CFGStmtMap`, `ParentMap`, reachability analysis, bump allocator, and build options; `getAnalysis<T>()` lazily instantiates analysis objects by tag; `LocationContext` and `StackFrame` model call-stack contexts; `AnalysisDeclContextManager` caches contexts per `Decl` and owns `BodyFarm` plus `LocationContextManager`.
- Dependencies/integration: this is the hub that ties AST declarations, CFG construction, body synthesis, per-analysis caches, and interprocedural stack modeling together.
- Risks/study notes: analysis results are heavily cache-backed and lifetime-bound to the manager; CFG build options materially affect downstream analyses; `ManagedAnalyses` is stored behind an opaque map entry, so tag uniqueness is critical.

## `sources/llvm-project/clang/include/clang/Analysis/AnnexKDetection.h`
- Purpose: declares a utility that decides whether C11 Annex K bounds-checking interfaces are available in the current translation unit.
- Important symbols: `analysis::isAnnexKAvailable(Preprocessor *, const LangOptions &)`.
- Dependencies/integration: uses preprocessor macro state plus language options; intended for analyses that need to know whether safer Annex K libc APIs are available.
- Risks/study notes: the documented contract is exact: C11 mode, `__STDC_LIB_EXT1__`, and `__STDC_WANT_LIB_EXT1__ == 1`.

## `sources/llvm-project/clang/include/clang/Analysis/AnyCall.h`
- Purpose: normalizes several callable forms into one abstraction for downstream analyses.
- Important symbols: `AnyCall::Kind` distinguishes functions, ObjC methods, blocks, destructors, constructors, inherited constructors, allocators, and deallocators; constructors accept both AST expressions and declarations; `forExpr`/`forDecl` return `std::optional<AnyCall>`; query methods expose parameters, return type, identifier, decl, expr, and kind.
- Dependencies/integration: depends on Clang AST call-expression families and declaration hierarchies; useful wherever analysis code wants “call-like” handling without duplicating AST switching.
- Risks/study notes: `Decl *D` may be null for indirect calls; block support is incomplete on the declaration side (`forDecl` has a FIXME); return-type lookup differs depending on whether a concrete expression is present.

## `sources/llvm-project/clang/include/clang/Analysis/BodyFarm.h`
- Purpose: factory/cache for synthesized function and Objective-C method bodies used during analysis.
- Important symbols: `BodyFarm::getBody(const FunctionDecl *)` and `getBody(const ObjCMethodDecl *)`; `BodyMap` caches `std::optional<Stmt *>` per `Decl`.
- Dependencies/integration: owned by `AnalysisDeclContextManager`; can delegate to a `CodeInjector` for externally provided bodies.
- Risks/study notes: synthesized bodies can change analysis coverage significantly; use of `optional<Stmt *>` means both “cached miss” and “cached body” are represented explicitly.

## `sources/llvm-project/clang/include/clang/Analysis/CFG.h`
- Purpose: defines Clang’s source-level intra-procedural CFG representation and build configuration.
- Important symbols: `CFGElement` and its wrappers model statements, constructors, record-typed calls, initializers, scope markers, lifetime markers, temporary/full-expression cleanup, loop exits, cleanup functions, and multiple destructor forms; `CFGTerminator` distinguishes branch kinds; `CFGBlock` stores elements, label, terminator, loop-target metadata, predecessor/successor edges, and filtered iterators; `CFG::BuildOptions` controls CFG richness (`AddImplicitDtors`, `AddLifetime`, `AddScopes`, `AddLoopExit`, `AddVirtualBaseBranches`, etc.); `CFG` owns entry/exit blocks, synthetic `DeclStmt` mappings, and graph-printing hooks.
- Dependencies/integration: built from AST plus `ASTContext`; consumed by most analyses in this subset through `AnalysisDeclContext`; LLVM `GraphTraits` specializations make CFGs usable with generic graph algorithms.
- Risks/study notes: successor ordering is semantically meaningful and documented; some successors may be null or optimized away; richer element kinds only exist when the corresponding build flags are enabled; block element storage is reverse-oriented internally, so iterator semantics matter.

## `sources/llvm-project/clang/include/clang/Analysis/CFGBackEdges.h`
- Purpose: declares utilities for finding back edges in Clang CFGs, including unstructured loops caused by `goto`.
- Important symbols: `findCFGBackEdges`, `findNonStructuredLoopBackedgeNodes`, and `isBackedgeCFGNode`.
- Dependencies/integration: operates directly on `CFG`/`CFGBlock`; complements built-in structured-loop metadata like `CFGBlock::getLoopTarget()`.
- Risks/study notes: API explicitly covers irreducible/unstructured CFGs, not just structured language loops.

## `sources/llvm-project/clang/include/clang/Analysis/CFGStmtMap.h`
- Purpose: maps `Stmt *` nodes back to the `CFGBlock *` that contains them.
- Important symbols: `CFGStmtMap(const CFG &, const ParentMap &)` builds the mapping; `getBlock(const Stmt *)` handles ordinary statements, terminators, `CaseStmt`, and `LabelStmt`.
- Dependencies/integration: used by analyses that need to jump from AST nodes to CFG placement; depends on both CFG and parent relationships.
- Risks/study notes: the comments clarify that terminators map to the terminator block rather than any block-level-expression placement, which matters for short-circuit expressions.

## `sources/llvm-project/clang/include/clang/Analysis/CallGraph.h`
- Purpose: AST-based call graph for functions/methods whose bodies or declarations are available in the current translation unit.
- Important symbols: `CallGraph` is a `DynamicRecursiveASTVisitor` that owns `CallGraphNode`s in a `DenseMap`; `Root` is a virtual external-entry node; `includeInGraph`/`includeCalleeInGraph` gate node creation; `addToCallGraph` traverses declarations; `CallGraphNode` stores a `Decl *` and `CallRecord`s of callees plus associated `Expr *`.
- Dependencies/integration: built from AST declarations, with LLVM graph traits for traversal/visualization; integrates with block literals via `addNodesForBlocks`.
- Risks/study notes: precision is intentionally limited to available TU information; function template definitions are skipped until instantiation; `CallRecord` equality/hash ignore the call-expression field, so multiple call sites to the same callee compare equal in dense containers.
