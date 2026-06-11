## `sources/llvm-project/clang/lib/Sema/SemaOpenMP.cpp`

This chunk implements a large part of Clang semantic analysis for OpenMP executable directives, `declare simd`, `declare variant`, loop canonicalization, and parts of atomic validation. It converts parsed OpenMP clauses and captured statements into typed AST directive nodes while enforcing OpenMP version-specific restrictions.

Important symbols and logic:

- Directive dispatch switch routes `OpenMPDirectiveKind` values to `ActOnOpenMP*Directive` builders, using `ClausesWithImplicit`, `AStmt`, source locations, and loop DSA state.
- Implicit clauses are synthesized for firstprivate/private/map behavior, including `detach`, task reductions, target map defaults, and OpenMP 5.0 default mappers.
- `ActOnOpenMPDeclareSimdDirective` validates `declare simd` use on a single function declaration, checks `simdlen`, `uniform`, `aligned`, `linear`, and linear-step expressions, then attaches `OMPDeclareSimdDeclAttr`.
- `ActOnOpenMPDeclareVariantDirective`, `checkOpenMPDeclareVariantFunction`, and `ActOnOpenMPCall` implement variant matching and call rewriting using `OMPTraitInfo`, `TargetOMPContext`, `VariantMatchInfo`, and `OMPDeclareVariantAttr`.
- `setPrototype` synthesizes prototype parameter declarations for compatible old-style C function declarations.
- `ActOnFinishedFunctionDefinitionInOpenMPAssumeScope` attaches scoped/global `OMPAssumeAttr` to finished functions.
- `OMPDeclareVariantScope` support rewrites variant function names using OpenMP variant mangling and can create implicit base declarations.
- `setBranchProtectedScope` marks captured OpenMP structured blocks as `nothrow` and records branch-protected scope state.
- `LoopIterationSpace`, `OpenMPIterationSpaceChecker`, `ForSubExprChecker`, `LoopCounterRefChecker`, and `checkOpenMPLoop` implement canonical loop recognition, collapse/ordered loop analysis, non-rectangular loop dependency handling, iteration-count construction, counter updates, runtime scheduling helper expressions, and ordered/doacross loop data.
- Loop directive handlers include `ActOnOpenMPSimdDirective`, `ActOnOpenMPForDirective`, `ActOnOpenMPForSimdDirective`, generic `loop` variants, `parallel for`, and `parallel for simd`.
- Structural directive handlers validate and build `sections`, `section`, `dispatch`, `single`, `master`, `masked`, `critical`, `task`, `taskwait`, `taskgroup`, `flush`, `depobj`, `scan`, and `ordered`.
- `OpenMPAtomicUpdateChecker`, `OpenMPAtomicCompareChecker`, and `OpenMPAtomicCompareCaptureChecker` parse and validate allowed `atomic update`, `atomic compare`, and `atomic compare capture` statement forms. The visible `ActOnOpenMPAtomicDirective` begins memory-order and atomic-clause validation.

Dependencies and integration:

- Deeply depends on Clang AST/Sema infrastructure: `Expr`, `Stmt`, `Decl`, `FunctionDecl`, `VarDecl`, `CapturedStmt`, `QualType`, `ASTContext`, `Scope`, diagnostics, implicit conversions, overload resolution, and AST node construction.
- Uses OpenMP semantic state from `DSAStackTy`: current directive, data-sharing attributes, loop-control variables, ordered/doacross clauses, cancel/taskgroup state, target locations, assumptions, and construct traits.
- Produces AST nodes such as `OMPParallelDirective`, `OMPSimdDirective`, `OMPForDirective`, `OMPTaskDirective`, `OMPOrderedDirective`, etc., which downstream CodeGen relies on.
- Helper expressions built in `OMPLoopBasedDirective::HelperExprs` encode lowered loop bounds, iteration variables, preconditions, counters, final values, scheduling variables, and combined-loop bounds for code generation.
- Uses LLVM containers/utilities heavily: `SmallVector`, `DenseMap`, `SmallPtrSet`, `MapVector`, `APSInt`, `StringRef`, `append_range`, and OpenMP trait utilities.

Risks and fragile areas:

- Loop canonicalization is highly stateful. `OpenMPIterationSpaceChecker` relies on strict call ordering: init, condition, increment, then expression synthesis. Incorrect reuse could trip assertions or produce invalid helper expressions.
- Non-rectangular loop support has subtle dependency constraints: it rejects dependency on the current loop counter, multiple inconsistent outer counters, unsupported directives, and record-type/random-access iterator dependencies.
- Iteration-count math deliberately reorganizes expressions and widens/casts types to avoid overflow. Changes here can affect ABI/runtime expectations because OpenMP runtime scheduling expects specific 32-bit or 64-bit integer forms.
- `checkOpenMPLoop` builds many optional helper expressions. Some directive kinds only populate worksharing/runtime fields conditionally, so consumers must tolerate null fields where appropriate.
- `declare variant` call rewriting uses tentative analysis and falls back through applicable variants. Compatibility checks around member functions, appended interop args, templates, and function prototypes are easy to regress.
- Atomic checking relies on AST shape matching and expression profiling to prove repeated `x` references designate the same expression. Overloaded operators, dependent contexts, and compound statements are special cases.
- Several diagnostics are version-gated (`OpenMP >= 50`, `>= 60`, `<= 45`), so behavior depends strongly on `LangOpts.OpenMP`.

Study notes:

- Read this chunk as three major subsystems: directive dispatch/building, OpenMP loop lowering, and atomic/variant validation.
- For loop directives, follow the path: `ActOnOpenMP*LoopDirective` -> `checkOpenMPLoop` -> `checkOpenMPIterationSpace` -> `OpenMPIterationSpaceChecker`.
- For `declare variant`, follow declaration-time validation through `checkOpenMPDeclareVariantFunction` and runtime call specialization through `ActOnOpenMPCall`.
- For structured-block directives, most handlers first validate clause combinations or statement shape, then mark branch-protected scope, then create the corresponding `OMP*Directive` AST node.
- For atomics, the visible implementation is mostly recognizer code: it maps source statement forms into semantic pieces like `X`, `V`, `E`, `D`, condition expressions, and update expressions for later directive construction.
