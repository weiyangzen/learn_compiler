## `sources/llvm-project/clang/lib/Sema/SemaLambda.cpp`
Purpose: Clang Sema implementation for C++ lambda semantics. This file builds lambda closure types, call operators, captures, conversion operators, numbering/mangling state, return-type deduction, and instantiation support for nested/generic lambdas.

Important symbols and behavior:
- `getStackIndexOfNearestEnclosingCaptureReadyLambda` and `clang::getStackIndexOfNearestEnclosingCaptureCapableLambda` implement the two-stage search for enclosing lambdas that may legally capture a variable or `this`, distinguishing “ready” from actually “capable” via `tryCaptureVariable` / `CheckCXXThisCapture`.
- `createLambdaClosureType`, `CreateLambdaCallOperator`, `CompleteLambdaCallOperator`, `handleLambdaNumbering` are the core closure/call-operator construction pipeline. `handleLambdaNumbering` ties lambdas to `MangleNumberingContext`, including forced numbering for CUDA/HIP/SYCL and special handling for inline/template/module-purview contexts.
- `getCurrentMangleNumberContext` is ABI-sensitive logic for deciding when lambdas require stable mangling across TUs, especially default arguments, data members, inline/template variables, concepts, and externally visible module entities.
- `getLambdaType`, `getDummyLambdaType`, `buildTypeForLambdaCallOperator`, `buildLambdaScopeReturnType`, `deduceClosureReturnType` implement lambda declarator parsing and result-type handling, including dependent/generic lambdas, C++14 auto deduction, and a non-C++ enum-return compatibility path for blocks.
- Init-capture support is split across `buildLambdaInitCaptureInitialization`, `createLambdaInitCaptureVarDecl`, `addInitCapture`; these synthesize `VarDecl`s for captures, deduce `auto` / `auto&`, analyze initialization, and preserve pack-expansion information.
- `ActOnLambdaExpressionAfterIntroducer`, `ActOnLambdaClosureQualifiers`, `ActOnLambdaClosureParameters`, `ActOnStartOfLambdaDefinition`, `ActOnLambdaExpr`, `BuildLambdaExpr`, `ActOnLambdaError` form the top-level parser/Sema lifecycle from introducer through body finalization or recovery.
- Conversion support: `addFunctionPointerConversion(s)` emits implicit conversion operators for captureless lambdas, including MSVC-specific calling-convention fanout; `addBlockPointerConversion` adds ObjC block conversion; `BuildBlockForLambdaConversion` constructs block literals for lambda-to-block conversion.
- `DiagnoseInvalidExplicitObjectParameterInLambda` enforces the C++2b explicit object parameter rule for lambdas, including derivation/access checks and cached cast paths in `Context.LambdaCastPaths`.
- `BuildCaptureInit`, `BuildCaptureField`, `CaptureHasSideEffects`, `DiagnoseUnusedLambdaCapture`, `ConstructFixItRangeForUnusedCapture` cover capture materialization, closure fields, warnings, and safe fix-it generation.
- Instantiation path: `getPatternFunctionDecl`, `addInstantiatedCapturesToScope`, and `LambdaScopeForCallOperatorInstantiationRAII` reconstruct scope state for generic/nested lambda instantiations, with a workaround for deferred body-instantiation gaps.

Dependencies and integration:
- Deeply coupled to `clang::Sema`, `LambdaScopeInfo`, `CapturingScopeInfo`, AST decl/expr types, template machinery, initialization analysis, diagnostics, and target/language options.
- Integrates with CUDA, SYCL, OpenMP, ARM SME checks, module mangling policy, constant-expression analysis, and block semantics.
- The file is both language-rules enforcement and ABI plumbing: capture legality and emitted closure identity are handled together.

Risks and tricky areas:
- Capture propagation across dependent nested lambdas is subtle; the “capture-ready” vs “capture-capable” split exists to avoid speculative or illegal outer captures.
- Mangling/numbering rules are easy to regress because they depend on ABI, template dependence, inline/module visibility, and device compilation modes.
- `addFunctionPointerConversion` reuses call-operator parameters in `TypeLoc` structures to preserve trailing-return-type references; this is intentionally delicate and noted with FIXME comments.
- `BuildLambdaExpr` delays some diagnostics and shadowing handling until the full capture list is known; reordering logic here can affect warning quality and AST correctness.
- `addInstantiatedCapturesToScope` explicitly documents a workaround for missing deferred lambda body instantiation, so template/capture bugs may cluster here.

Study notes:
- Read this as a state machine over `LambdaScopeInfo`: introducer parsing populates scope info, definition building attaches AST nodes, finalization converts scope captures into closure fields and `LambdaExpr`.
- For debugging capture bugs, trace `tryCaptureVariable` / `CheckCXXThisCapture` calls and the transition from `sema::Capture` to `LambdaCapture` plus `FieldDecl`.
- For ABI issues, focus on `getCurrentMangleNumberContext` and `handleLambdaNumbering`; for generic lambda instantiation issues, focus on `LambdaScopeForCallOperatorInstantiationRAII`.

## `sources/llvm-project/clang/lib/Sema/SemaLifetimeSafety.h`
Purpose: Sema-facing adapter for Clang’s lifetime safety analysis. It translates analysis findings into concrete Sema diagnostics, notes, and fix-its, and exposes a lightweight “is this analysis enabled?” gate.

Important symbols and behavior:
- `IsLifetimeSafetyEnabled(Sema&, const Decl*)` checks either `LangOpts.DebugRunLifetimeSafety` or whether any lifetime-safety warning diagnostics are enabled at the declaration location. This avoids running/reporting analysis when all related warnings are ignored.
- `LifetimeSafetySemaHelperImpl` implements `LifetimeSafetySemaHelper` and is the bridge from abstract analysis events to `Sema::Diag(...)`.
- Reporting methods cover the main hazard classes:
  - `reportUseAfterScope`, `reportUseAfterReturn`, `reportUseAfterInvalidation` for dangling uses after scope exit, return, invalidation, or delete.
  - `reportDanglingField`, `reportDanglingGlobal`, `reportInvalidatedField`, `reportInvalidatedGlobal` for escaping references tied to fields/globals later dangling or invalidated.
  - `reportLifetimeboundViolation`, `reportMisplacedLifetimebound`, `suggestLifetimeboundToParmVar`, `suggestLifetimeboundToImplicitThis` for `[[clang::lifetimebound]]` diagnostics and fix-it suggestions.
  - `reportNoescapeViolation` for `noescape` parameters escaping via return, field, or global storage.
  - `addLifetimeBoundToImplicitThis` delegates to `Sema` mutation support.
- Several overloads distinguish expression-based issues from parameter-based issues so diagnostics can point either to an expression use site or a parameter declaration range.
- Suggestion helpers use `Lexer::getLocForEndOfToken` and, for trailing-return methods, `Lexer::findPreviousToken` to choose syntactically valid attribute insertion points.

Dependencies and integration:
- Depends on the lifetime analysis framework headers `LifetimeAnnotations.h` and `LifetimeSafety.h`, Clang diagnostics (`DiagnosticSema.h`), lexical token utilities (`Lexer.h`), and `Sema.h`.
- The class is purely a reporting shim: the actual lifetime analysis is elsewhere; this file is where analysis results become end-user warnings and automated annotation suggestions.
- Diagnostic IDs are hardcoded here, so this header must track the lifetime-safety diagnostics inventory in `DiagnosticSema`.

Risks and tricky areas:
- Fix-it placement is syntax-sensitive, especially unnamed parameters, parameters with default arguments, and methods with trailing return types; incorrect insertion points would yield broken source rewrites.
- `IsLifetimeSafetyEnabled` enumerates warning IDs manually, so adding new lifetime warnings elsewhere without updating this list could silently suppress expected analysis.
- The helper assumes relevant attributes exist in some reporting paths (`assert` on `LifetimeBoundAttr` retrieval); misuse by the analysis layer would trip assertions in debug builds.

Study notes:
- This file is best read as the diagnostic contract for the lifetime analysis subsystem: each method corresponds to one class of finding the analysis can emit.
- When tracing a warning, start from the diagnostic ID used here, then map back to the analysis callback that invokes the helper.
- Because this is a header-only implementation, changes here affect all users at include time and should stay lightweight and semantically aligned with the underlying analysis API.
