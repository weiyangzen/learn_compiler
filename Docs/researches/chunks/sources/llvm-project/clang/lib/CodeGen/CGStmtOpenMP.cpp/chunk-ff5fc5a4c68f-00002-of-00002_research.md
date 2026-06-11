## `sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp`

Partial chunk of Clang CodeGen for OpenMP statement/directive emission. This region lowers several OpenMP constructs into LLVM IR and OpenMP runtime/IRBuilder calls, especially `distribute`, `ordered`, `atomic`, target/offload, teams, taskloop, generic loop, and simple executable directives.

**Purpose and Integration Role**

This code sits in `CodeGenFunction` and translates Clang AST OpenMP directives into IR-level control flow, runtime calls, outlined functions, privatization scopes, and target offload entry points. It bridges semantic OpenMP directive objects such as `OMPLoopDirective`, `OMPAtomicDirective`, `OMPTargetDirective`, etc. with `CGOpenMPRuntime` and `llvm::OpenMPIRBuilder`.

**Important Symbols and Behavior**

- `EmitOMPDistributeLoop`: emits distribute loop setup, precondition checks, helper variables, firstprivate/private/reduction/lastprivate handling, static or dynamic distribute scheduling, simd finalization, and runtime finish calls.
- `emitOMPDistributeDirective` / `EmitOMPDistributeDirective`: wrappers that emit distribute as an inlined directive.
- `EmitOMPOrderedDirective`: supports ordered depend/doacross and ordered threads/simd paths. Uses `OpenMPIRBuilder` when enabled; otherwise falls back to runtime callbacks.
- Atomic helpers:
  - `emitOMPAtomicReadExpr`
  - `emitOMPAtomicWriteExpr`
  - `emitOMPAtomicUpdateExpr`
  - `emitOMPAtomicCaptureExpr`
  - `emitOMPAtomicCompareExpr`
  - `EmitOMPAtomicDirective`
- `EmitOMPAtomicSimpleUpdateExpr` tries to use LLVM `atomicrmw` when possible, otherwise falls back to compare-and-swap update logic.
- `emitOMPAtomicCompareExpr` delegates compare/capture/fail-only atomic compare generation to `OpenMPIRBuilder::createAtomicCompare`.
- Target/offload helpers:
  - `emitCommonOMPTargetDirective`
  - `EmitOMPTargetDeviceFunction`
  - `EmitOMPTargetDirective`
  - many `EmitOMPTarget*DeviceFunction` and directive emitters
- Teams helpers:
  - `emitCommonOMPTeamsDirective`
  - `EmitOMPTeamsDirective`
  - combined target/teams/distribute/parallel/simd variants
- Data mapping:
  - `EmitOMPUseDevicePtrClause`
  - `EmitOMPUseDeviceAddrClause`
  - `EmitOMPTargetDataDirective`
  - `EmitOMPTargetEnterDataDirective`
  - `EmitOMPTargetExitDataDirective`
  - `EmitOMPTargetUpdateDirective`
- Taskloop support:
  - `EmitOMPTaskLoopBasedDirective`
  - `EmitOMPTaskLoopDirective`
  - masked/master/parallel taskloop variants
- Generic loop support:
  - `EmitOMPGenericLoopDirective`
  - `EmitOMPParallelGenericLoopDirective`
  - `EmitOMPTeamsGenericLoopDirective`
  - target parallel/teams generic loop variants
- `EmitSimpleOMPExecutableDirective`: fallback/inlined emission for simpler executable directives, with special treatment for scan, simd, tasking firstprivates, loop counters, and lastprivate conditional updates.

**Dependencies**

Visible code depends heavily on:

- Clang AST OpenMP directive and clause types: `OMP*Directive`, `OMP*Clause`, `OMPLoopDirective`, `OMPAtomicDirective`, etc.
- Clang CodeGen infrastructure: `CodeGenFunction`, `CodeGenModule`, `LValue`, `RValue`, `Address`, `LexicalScope`, `OMPLexicalScope`, `OMPPrivateScope`.
- OpenMP runtime abstraction: `CGOpenMPRuntime`.
- LLVM IR primitives: `llvm::Value`, `llvm::Function`, `llvm::BasicBlock`, `llvm::AtomicOrdering`, `llvm::AtomicRMWInst`, `llvm::OpenMPIRBuilder`.
- OpenMP semantic enums: `OpenMPDirectiveKind`, `OpenMPClauseKind`, schedule kinds, bind kinds, interop types.

**Configuration and Feature Switches**

- `CGM.getLangOpts().OpenMPIRBuilder` selects IRBuilder-based ordered/cancel/atomic compare paths in some cases.
- `CGM.getLangOpts().OpenMPIsTargetDevice` controls whether target regions are emitted inline on device.
- `CGM.getLangOpts().OMPTargetTriples.empty()` disables offload/data mapping emission when no targets are configured.
- `CGM.getLangOpts().OpenMPOffloadMandatory` reports mandatory-offload diagnostics if target offload cannot be emitted.
- `CGM.getLangOpts().OpenMP < 51` preserves older OpenMP atomic capture flush behavior.
- `NDEBUG` gates debug-only target teams loop codegen status logging.

**Risks and Subtle Areas**

- Atomic lowering is highly type- and ordering-sensitive. `atomicrmw` is only used for supported scalar/simple lvalues and target-supported atomic widths; otherwise CAS fallback is required.
- Flush placement differs by atomic clause kind and OpenMP version, especially capture behavior before OpenMP 5.1.
- Target offload entry emission depends on constant-folded `if` clauses and available target triples; wrong handling can silently change host/device behavior.
- Device pointer/address privatization in `target data` relies on matching captured declarations, including `OMPCapturedExprDecl` member expressions.
- Combined directives reuse lower-level emitters with different `InnermostKind` values; mislabeling affects runtime calls, cancellation, reductions, and outlining.
- Taskloop code assumes captured parameter positions for lower bound, upper bound, stride, and last-iteration values.
- Generic loop lowering dispatches based on `bind` clause; unknown/unimplemented cases inline the underlying statement, which may not provide full OpenMP semantics.

**Study Notes**

Read this chunk as a dispatcher layer plus many specialized lowering paths. Most directive emitters follow a pattern: establish lexical/private scope, emit clause initialization, call a common runtime/IRBuilder helper, emit body or nested directive, then finalize reductions/lastprivate/linear state. For understanding behavior, track three things for each construct: the AST directive object, the runtime/IRBuilder call it maps to, and the scope/private state active around the generated body.
