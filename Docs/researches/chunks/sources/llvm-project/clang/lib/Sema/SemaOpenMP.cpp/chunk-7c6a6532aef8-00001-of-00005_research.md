## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large portion of Clang’s semantic analysis support for OpenMP directives, especially data-sharing attributes, capture behavior, OpenMP region setup/teardown, target mapping decisions, and validation for directives/clauses.

**Purpose**

- Maintains OpenMP semantic state during parsing/Sema through `DSAStackTy`, a stack of per-directive data-sharing and mapping metadata.
- Determines whether declarations are `private`, `firstprivate`, `shared`, `threadprivate`, `groupprivate`, `reduction`, mapped, implicitly captured, or captured by reference/value.
- Builds helper AST nodes for OpenMP lowering, including implicit variables, captured expressions, task reduction descriptors, captured region parameters, and canonical loop helper functions.
- Performs diagnostics for invalid OpenMP nesting, duplicate/incompatible clauses, invalid variable use, allocator restrictions, `requires` ordering, and host/device function-call legality.

**Important Symbols And Configuration**

- `DSAStackTy`: central state object for OpenMP Sema. Tracks:
  - `SharingMapTy` entries per nested directive.
  - explicit DSA clauses via `SharingMap`.
  - `Threadprivates`, `Groupprivates`.
  - default data-sharing settings: `DSA_none`, `DSA_shared`, `DSA_private`, `DSA_firstprivate`.
  - OpenMP 5+ `defaultmap` behavior by variable category.
  - loop-control variables, mapped expression components, ordered/nowait/untied/cancel state, task reductions, allocators, declare-target link globals, scan usage, construct traits.
- `DSAVarData`: returned DSA query result containing directive kind, clause kind, modifier, source expression, private copy, implicit location, and pointee-applied flag.
- `getDSA`, `getTopDSA`, `getImplicitDSA`, `hasDSA`, `hasExplicitDSA`: core data-sharing lookup routines.
- `isOpenMPCapturedByRef`: target capture policy implementation, including special handling for scalar/pointer/aggregate variables, `map`, `has_device_addr`, `defaultmap`, reductions, allocator declarations, and runtime `uintptr_t` size/alignment constraints.
- `isOpenMPCapturedDecl`, `isOpenMPPrivateDecl`, `setOpenMPCaptureKind`: bridge DSA decisions into Clang capture machinery.
- `ActOnOpenMPRegionStart` / `ActOnOpenMPRegionEnd`: create and close captured regions, mark implicit references, validate clause combinations, and finalize captures.
- `ActOnOpenMPExecutableDirective`: validates nesting, adds implicit `bind` for `loop`, gathers implicit clauses, and invokes `DSAAttrChecker`.
- `DSAAttrChecker`: AST visitor that discovers implicit firstprivate/private/map requirements and reports DSA violations.
- `CheckOMPThreadPrivateDecl`, `CheckOMPGroupPrivateDecl`, `ActOnOpenMPAllocateDirective`, `CheckOMPRequiresDecl`: directive-specific declaration validation.
- `ActOnOpenMPCanonicalLoop`: wraps `for` / range-for loops into `OMPCanonicalLoop` with generated distance and loop-variable closures.

OpenMP version gates are frequent, using `LangOpts.OpenMP` thresholds such as `<= 31`, `>= 50`, `> 50`, `>= 52`, and `>= 60`. Target/device behavior depends on `OpenMPIsTargetDevice`, `OpenMPUseTLS`, `OpenMPCUDAMode`, `OpenMPOffloadMandatory`, `OpenMPNoNestedParallelism`, and `OpenMPExtensions`.

**Dependencies**

This code is tightly coupled to Clang Sema and AST internals:

- AST nodes: `DeclRefExpr`, `MemberExpr`, `CapturedStmt`, `OMPExecutableDirective`, clause classes, `VarDecl`, `FieldDecl`, `FunctionDecl`, `OMPCapturedExprDecl`.
- Sema services: diagnostics, lookup, typo correction, capture handling, expression building, declaration initialization, captured region APIs.
- OpenMP metadata helpers from `clang/Basic/OpenMPKinds.h` and `llvm::omp`, such as `isOpenMPTargetExecutionDirective`, `getOpenMPCaptureRegions`, directive/clause names, trait properties.
- LLVM containers and utilities: `SmallVector`, `DenseMap`, `SmallDenseMap`, `SetVector`, `PointerEmbeddedInt`, `PointerUnion`, `IndexedMap`.
- AST mutation listeners are notified when variables are marked `threadprivate`, `groupprivate`, or `allocate`.

**Integration Role**

This file sits between parsing and AST/codegen-facing OpenMP representation. It validates OpenMP syntax/semantic rules, annotates declarations, creates implicit clauses/captures, and prepares helper expressions required later by Clang CodeGen/OpenMP lowering.

Notable integration points visible here:

- `SemaOpenMP::InitDataSharingAttributesStack` installs `DSAStackTy` behind `VarDataSharingAttributesStack`.
- Captured regions are created through `SemaRef.ActOnCapturedRegionStart/End`.
- Implicit helper declarations use `buildVarDecl`, `buildDeclRefExpr`, `buildCaptureDecl`, and `buildCapture`.
- OpenMP target capture behavior is encoded into capture attributes such as `OMPCaptureKindAttr`.
- `OMPRequiresDecl`, `OMPThreadPrivateDecl`, `OMPGroupPrivateDecl`, and `OMPAllocateDecl` are created and inserted into the current declaration context.
- `finalizeOpenMPDelayedAnalysis` connects declare-target device typing to delayed host/device diagnostics.

**Risks And Fragile Areas**

- `DSAStackTy` stores many independent OpenMP state flags in one structure; changes to push/pop, ignored stack levels, or current function-scope tracking can affect unrelated directives.
- `isOpenMPCapturedByRef` encodes a dense target-mapping policy table. Pointer/array-section/defaultmap interactions are especially easy to regress.
- Several APIs rely on stack-level arithmetic where levels are outer-to-inner while iterators run inner-to-outer. Off-by-one mistakes would affect captures and DSA lookup.
- Some methods assert strongly on current directive kind or stack state; invalid call ordering could crash in assertion builds.
- `isUsesAllocatorsDecl(unsigned Level, const Decl *D)` ignores its `Level` argument and checks the top stack element in the visible code. That may be intentional or a bug risk.
- `getParentLoopControlVariable` checks `Parent->LCVMap.size() < I`; if `I` is one-based elsewhere, boundary behavior deserves careful review.
- `ActOnOpenMPCanonicalLoop` uses `llvm_unreachable` for unexpected loop shapes; it assumes earlier canonical-loop validation has already normalized input.
- This chunk ends mid-function inside `ActOnOpenMPExecutableDirective`, so implicit clause finalization and later directive creation behavior are not visible.

**Study Notes**

- Start with `DSAStackTy`: it is the conceptual backbone for OpenMP Sema in this file.
- Then trace a directive lifecycle:
  1. `StartOpenMPDSABlock`
  2. `ActOnOpenMPRegionStart`
  3. clause parsing / DSA registration
  4. `ActOnOpenMPRegionEnd`
  5. `ActOnOpenMPExecutableDirective`
  6. `EndOpenMPDSABlock`
- For target offload behavior, focus on `isOpenMPCapturedByRef`, `DSAAttrChecker::VisitDeclRefExpr`, and implicit map generation.
- For diagnostics, study `checkNestingOfRegions`, `checkIfClauses`, `checkReductionClauses`, `checkAllocateClauses`, and `reportOriginalDsa`.
- For loop lowering, `ActOnOpenMPCanonicalLoop`, `buildDistanceFunc`, and `buildLoopVarFunc` show how Sema converts C/C++ loops into OpenMP canonical loop metadata.
