## `sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp`

Purpose: emits LLVM IR for Clang OpenMP executable directives. This chunk covers large parts of statement-level OpenMP lowering: lexical/private scope setup, captured-region outlined functions, parallel/loop/simd/worksharing/sections/single/master/masked/critical/task/taskgroup/flush/depobj/scan handling, and bridge paths to `llvm::OpenMPIRBuilder`.

Important symbols and helpers:
- `getEffectiveDirectiveKind()` remaps `omp loop bind(...)` into effective `for`, `distribute`, or `simd` semantics.
- `OMPLexicalScope`, `OMPParallelScope`, `OMPTeamsScope`, `OMPLoopScope`, `OMPSimdLexicalScope` manage source scopes, pre-init emission, captured variables, and inlined shared/private mappings.
- `GenerateOpenMPCapturedStmtFunction()` and `GenerateOpenMPCapturedStmtFunctionAggregate()` create outlined OpenMP helper functions, including reduced-debug-info wrapper functions and target/device-kernel calling conventions.
- Clause emitters include `EmitOMPFirstprivateClause`, `EmitOMPPrivateClause`, `EmitOMPCopyinClause`, `EmitOMPLastprivateClauseInit/Final`, `EmitOMPReductionClauseInit/Final`, `EmitOMPLinearClause*`, and `EmitOMPPrivateLoopCounters`.
- Loop lowering centers on `EmitOMPInnerLoop`, `EmitOMPOuterLoop`, `EmitOMPWorksharingLoop`, `EmitOMPForOuterLoop`, `EmitOMPDistributeOuterLoop`, `EmitOMPLoopBody`, and SIMD helpers.
- OpenMPIRBuilder integration appears for parallel, canonical loops, simd, unroll, for, sections, section, master, masked, critical, and taskgroup when feature support is sufficient.
- Task support is concentrated in `EmitOMPTaskBasedDirective`, `EmitOMPTargetTaskBasedDirective`, `processInReduction`, `buildDependences`, and task/taskwait/taskgroup emitters.

Dependencies and integration:
- Deeply coupled to Clang AST OpenMP nodes (`OMPExecutableDirective`, `OMPLoopDirective`, clause classes, `CapturedStmt`) and CodeGen internals (`CodeGenFunction`, `CodeGenModule`, `CGOpenMPRuntime`, `ReductionCodeGen`, `OMPPrivateScope`, cleanup scopes).
- Emits runtime calls through `CGM.getOpenMPRuntime()` for barriers, parallel/task calls, reductions, worksharing dispatch/static init, target/task reductions, threadprivate access, allocation, depobj, and flush.
- Uses LLVM IR primitives directly for control flow, pointer/int casts, PHIs, loads/stores, function attributes, debug metadata, and intrinsic calls.
- OpenMPIRBuilder paths coexist with older runtime-specific lowering, with conservative feature checks before delegating.

Configuration-sensitive behavior:
- `LangOpts.OpenMPIRBuilder` selects newer builder lowering for supported constructs.
- `LangOpts.OpenMPSimd`, `OpenMPIsTargetDevice`, `OpenMPUseTLS`, target TLS support, OpenMP version, optimization level, sample profiles, GPU target status, SPIR-V target status, and reduced debug info all affect generated IR.
- SIMD metadata and vectorization behavior depend on `simdlen`, `safelen`, `order(concurrent)`, ordered-simd nesting, and inscan reductions.
- Schedule lowering handles static, dynamic, guided, runtime, auto, ordered, chunking, monotonic/nonmonotonic modifiers, and combined distribute/for bounds.

Risks and sharp edges:
- Many paths depend on exact AST shapes and clause-side generated helper expressions; bad assumptions often assert or hit `llvm_unreachable`.
- Captured variable handling is delicate: by-copy non-pointers may be cast through `uintptr_t`, VLAs require separate size tracking, and aggregate target paths use flat promoted `intptr_t` context arrays.
- Debug wrapper functions reorder IR functions and remap arguments, which is easy to break when changing parameter construction.
- OpenMPIRBuilder support is partial; unsupported clauses intentionally fall back, so feature expansion must preserve semantic parity.
- Lastprivate conditional, inscan reduction, task reduction, and combined distribute/parallel-for paths have complex synchronization/barrier requirements.
- Several comments flag technical debt, especially task reduction fixups and pointer/int conversions.

Study notes:
- Read this file by construct family: scopes/capture lowering first, then clause emitters, then loop lowering, then individual directive emitters.
- For any directive change, trace both the legacy runtime path and the `OpenMPIRBuilder` path if present.
- For loop work, follow the helper variables: iteration variable, last iteration, lower/upper bound, stride, is-last-iter, combined bounds, and dispatch bounds.
- For data-sharing bugs, inspect `OMPPrivateScope` population order and whether `Privatize()` happens before expression emission.
- This chunk ends inside `EmitOMPScanDirective`, so scan lowering is only partially visible here.
