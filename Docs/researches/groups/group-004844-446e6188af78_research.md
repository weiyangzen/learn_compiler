## `sources/llvm-project/clang/lib/Analysis/CFG.cpp`
- Purpose: primary implementation of Clang’s AST-to-CFG lowering. It builds `CFG`, `CFGBlock`, CFG elements/terminators, implicit destructor/lifetime/scope markers, and debug/printing utilities.
- Important symbols: `CFGBuilder` is the core stateful reverse-AST walker; `AddStmtChoice` controls when subexpressions become block-level CFG statements; `LocalScope` models automatic variable scope stacks for dtors/lifetime/scope begin/end; `TryResult` caches tri-state boolean folding for branch pruning; `TempDtorContext` mirrors branch structure when inserting temporary destructors.
- Build/config knobs: behavior is heavily gated by `CFG::BuildOptions` flags such as `AddImplicitDtors`, `AddLifetime`, `AddScopes`, `AddTemporaryDtors`, `AddEHEdges`, `AddInitializers`, `AddVirtualBaseBranches`, `AddStaticInitBranches`, `PruneTriviallyFalseEdges`, `AddRichCXXConstructors`, and forced block-expression tracking via `forcedBlkExprs`.
- Dependencies: consumes Clang AST node classes extensively (`Stmt`, `Expr`, `Decl`, ObjC/C++/SEH/OpenMP nodes), `ConstructionContext` for rich constructor/call modeling, and LLVM containers/utilities (`DenseMap`, `SmallVector`, `SaveAndRestore`, `BumpPtrAllocator`, graph writer/printing support).
- Integration role: this is the substrate for downstream analyses. Companion files here rely on the block graph, terminators, loop targets, labels, synthetic `DeclStmt`s, and CFG element kinds created in this file.
- Risks/limitations visible here: several explicit `FIXME`/`NYS` paths exist, especially around `@finally`/`__finally`, lifetime extension correctness for temporaries bound through declarations, dependent/template/VLA edge cases, and exception modeling. A large amount of correctness depends on subtle ordering rules, especially for short-circuit logic, assignments, temporaries, and scope-change handling across `goto`/`break`/`continue`.
- Study notes: follow `buildCFG()` first, then the `Visit*` family for control-flow constructs (`If`, loops, `Switch`, try/catch), then temporary destruction (`VisitForTemporaries*`), then construction-context plumbing, and finally printing/query helpers like `isLinear()`, `isInevitablySinking()`, `getLastCondition()`, and `getTerminatorCondition()`.

## `sources/llvm-project/clang/lib/Analysis/CFGBackEdges.cpp`
- Purpose: identifies CFG back edges and tags loop-like backedge sources that are not represented by structured loop metadata.
- Important symbols: `VisitClockTimes` stores DFS pre/post timestamps; `findCFGBackEdges()` performs iterative DFS from `CFG::getEntry()` and records edges to currently active ancestors; `findNonStructuredLoopBackedgeNodes()` filters backedge sources whose `getLoopTarget()` is null; `isBackedgeCFGNode()` treats either structured loop nodes or discovered non-structured backedge nodes as loop-backedge nodes.
- Dependencies: depends only on `CFG` APIs (`getEntry()`, block IDs, successor iterators, `getLoopTarget()`, terminators) plus LLVM `DenseMap`/`SmallDenseSet`.
- Integration role: augments CFG-based analyses with loop/backedge knowledge for irreducible or goto-driven cycles that `CFGBuilder` cannot encode purely via structured loop targets.
- Risks/limitations: traversal starts at entry and ignores unreachable subgraphs; non-structured detection is intentionally gated on presence of direct/indirect gotos, so unusual cycles without goto-based evidence are not specially classified here.
- Study notes: the implementation is textbook DFS with explicit stack; the key detail is that a backedge is detected when successor `Pre` exists but `Post` does not.

## `sources/llvm-project/clang/lib/Analysis/CFGReachabilityAnalysis.cpp`
- Purpose: provides reverse reachability queries between CFG blocks, cached per destination block.
- Important symbols: `CFGReverseBlockReachabilityAnalysis::isReachable()` memoizes by destination block ID; `mapReachability()` walks predecessors from `Dst` and fills a `BitVector`-backed reachable set.
- Dependencies: uses `CFGBlock` predecessor iteration and block IDs, plus LLVM `BitVector`; interface comes from `clang/Analysis/Analyses/CFGReachabilityAnalysis.h`.
- Integration role: supports clients that repeatedly ask “can `Src` reach `Dst`?” without recomputing a full graph search each time for the same destination.
- Risks/limitations: analysis is flow-sensitive at block granularity but mostly path-insensitive; it skips null predecessors and does not model feasibility beyond CFG connectivity. Caching is destination-centric, so worst-case memory grows with the number of queried destinations.
- Study notes: `Dst -> Dst` is not marked reachable unless `Dst` is rediscovered through a predecessor cycle; that behavior is explicit in `firstRun`.

## `sources/llvm-project/clang/lib/Analysis/CFGStmtMap.cpp`
- Purpose: builds a lookup from AST `Stmt*` to the `CFGBlock*` that contains it, with ancestor fallback through a `ParentMap`.
- Important symbols: `CFGStmtMap::getBlock()` walks `ParentMap::getParentIgnoreParens()` until it finds a mapped statement; the constructor populates `M` from block CFG statements, block labels, and terminators.
- Dependencies: relies on `ParentMap`, `CFG`, `CFGElement`/`CFGStmt`, and block label/terminator accessors.
- Integration role: gives later analyses a stable bridge from arbitrary AST nodes back to CFG placement, even when the exact node was not inserted as a block-level statement.
- Risks/limitations: mapping precision depends on what `CFGBuilder` chose to materialize as CFG statements; ancestor fallback can collapse a query onto a surrounding statement rather than an exact node.
- Study notes: terminators intentionally overwrite prior mappings, so a statement used both as an element elsewhere and as a block terminator resolves to the terminator block.

## `sources/llvm-project/clang/lib/Analysis/CMakeLists.txt`
- Purpose: defines the `clangAnalysis` library composition for this directory.
- Important configuration: `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP` and `Support`; `add_clang_library(clangAnalysis ...)` lists analysis sources including `CFG.cpp`, `CFGBackEdges.cpp`, `CFGReachabilityAnalysis.cpp`, `CFGStmtMap.cpp`, and `CallGraph.cpp`.
- Dependencies: library links against `clangAST`, `clangASTMatchers`, `clangBasic`, and `clangLex`; build-time dependencies include `omp_gen` and `ClangDriverOptions`.
- Integration role: this is the aggregation point that makes the CFG/call-graph implementations part of Clang’s analysis library and exposes subdirectories `plugins`, `FlowSensitive`, and `LifetimeSafety`.
- Risks/limitations: source registration order is straightforward, but feature availability here is implicitly shaped by linked AST/OpenMP support and generated OpenMP artifacts.
- Study notes: this file is the quickest confirmation that the analyzed sources are intended to ship together inside `clangAnalysis`, not as standalone tools.

## `sources/llvm-project/clang/lib/Analysis/CallGraph.cpp`
- Purpose: builds an AST-based call graph over declarations with bodies, including ordinary calls, block calls, constructor calls, `operator new`, default args/inits, lambdas, and limited ObjC message resolution.
- Important symbols: `CGBuilder` is a `StmtVisitor` that finds call sites; `getDeclFromCall()` resolves direct callees and block invokes; `addCalledDecl()` inserts graph edges; `CallGraph::includeInGraph()` and `includeCalleeInGraph()` filter nodes; `getOrInsertNode()` canonicalizes non-ObjC decls and attaches all nodes to `Root`.
- Dependencies: consumes Clang AST declarations/expressions, uses LLVM graph traits/postorder traversal/statistics, and relies on `CallGraphNode` storage from the public analysis header.
- Integration role: provides a translation-unit-local call graph for analyses and visualization, complementary to CFG-level intraprocedural flow modeling.
- Risks/limitations: it is AST-based and conservative. Indirect calls are mostly unresolved except for simple block calls; ObjC resolution only looks up private methods on the statically known receiver interface in the same translation unit; dependent function templates are skipped until instantiation.
- Study notes: `Root` is a synthetic supernode ensuring all discovered functions remain reachable for traversal/printing; constructor member initializers are visited explicitly after body traversal, which matters for C++ call coverage.
