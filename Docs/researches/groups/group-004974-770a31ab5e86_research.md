## `sources/llvm-project/clang/lib/Sema/SemaLookup.cpp`

- **Purpose:** central semantic name-lookup implementation for C, C++, Objective-C, OpenCL, HLSL, and module-aware lookup paths. This file owns unqualified/qualified lookup, overload-set shaping, ADL, builtin synthesis, visibility/reachability filtering, typo correction, visible-decl enumeration, and special-member lookup.
- **Important symbols / configuration:**
  - `UnqualUsingEntry` / `UnqualUsingDirectiveSet`: models transitive C++ `using namespace` effects for unqualified lookup.
  - `getIDNS`, `LookupResult::configure`, `LookupResult::resolveKind`: map lookup mode to identifier namespaces and collapse raw matches into `Found`, `FoundOverloaded`, `Ambiguous`, etc.
  - `LookupDirect`, `CppLookupName`, `LookupQualifiedName`, `LookupParsedName`, `LookupName`: main lookup pipeline.
  - Builtin handling: `LookupBuiltin`, OpenCL helpers (`getOpenCLEnumType`, `GetQualTypesForOpenCLBuiltin`, `InsertOCLBuiltinDeclarationsFromTable`), RISCV intrinsic manager hookup.
  - Implicit member injection: `ForceDeclarationOfImplicitMembers`, `DeclareImplicitMemberFunctionsWithName`, `LookupSpecialMember` and wrappers for ctor/assignment/dtor lookup.
  - Modules / visibility: `makeMergedDefinitionVisible`, `getDefiningModule`, `isUsableModule`, `isModuleVisible`, `isAcceptableSlow`, `isReachableSlow`, `findAcceptableDecl`.
  - ADL: `FindAssociatedClassesAndNamespaces`, `ArgumentDependentLookup`.
  - Typo correction: `TypoCorrectionConsumer`, `LookupPotentialTypoResult`, `CorrectTypo`, `diagnoseTypo`, `diagnoseMissingImport`.
  - Visible-decl traversal: `VisibleDeclsRecord`, `LookupVisibleHelper`, `LookupVisibleDecls`.
- **Dependencies:** heavily coupled to AST and Sema subsystems (`DeclContext`, `NamedDecl`, `CXXBasePaths`, templates, overload resolution, typo correction, module loader, preprocessor). Generated tables from `OpenCLBuiltins.inc` feed OpenCL builtin synthesis. Behavior is gated by many `LangOpts` flags: C++/C++11/C++23, OpenCL, HLSL, Objective-C, modules, MSVC compatibility, etc.
- **Integration role:** this is the semantic lookup hub between parsed names and actual declarations. Parser / semantic actions feed lookup requests here; the results drive overload resolution, access checking, module import diagnostics, special-member formation, builtin availability, and typo recovery.
- **Risks / sharp edges:**
  - Very high complexity and wide scope; small changes can affect unrelated languages or lookup modes.
  - Module visibility/reachability rules are subtle and partly implemented with caches / heuristics; several `FIXME` notes mark known fragility.
  - `LookupResult::resolveKind` contains delicate ambiguity pruning, tag-hiding, redeclaration preference, and internal-linkage equivalence logic.
  - Typo correction and visible-decl scans can be expensive; the file contains explicit performance guardrails and lazy-loading workarounds.
  - Some behavior is intentionally hacked around standard / implementation gaps, especially for placement allocation lookup, member specialization detection, and module-era ADL.
- **Study notes:** best entry path is `LookupParsedName` -> `LookupName` / `LookupQualifiedName` -> `LookupDirect` -> `LookupResult::resolveKind`. For modules, read `isAcceptableSlow` and `isModuleVisible`. For ADL, follow `FindAssociatedClassesAndNamespaces` then `ArgumentDependentLookup`. For typo recovery, start at `CorrectTypo`.

## `sources/llvm-project/clang/lib/Sema/SemaLoongArch.cpp`

- **Purpose:** target-specific semantic validation for LoongArch builtins, mainly enforcing required target features and immediate-operand ranges for scalar, LSX, and LASX intrinsics.
- **Important symbols / configuration:**
  - `SemaLoongArch::CheckLoongArchBuiltinFunctionCall`: single validation entrypoint.
  - Reads per-function feature state with `ASTContext::getFunctionFeatureMap` and builtin feature requirements via `BuiltinInfo.getRequiredFeatures`.
  - Uses `Builtin::evaluateRequiredTargetFeatures` to reject unsupported builtins when used outside a function context.
  - Immediate checking is entirely table-by-switch using `SemaRef.BuiltinConstantArgRange(...)`.
- **Dependencies:** depends on `TargetInfo`, `TargetBuiltins`, `ASTContext`, `Sema`, and LLVM integer helpers (`maxUIntN`, `minIntN`, `maxIntN`). Builtin IDs come from the `LoongArch::BI__builtin_*` namespace.
- **Integration role:** this plugs into the generic builtin-call semantic path and provides architecture-specific diagnostics before IR generation / instruction selection.
- **Risks / sharp edges:**
  - Large hand-maintained switch means coverage drift is possible when new builtins are added.
  - Range rules are duplicated as literals; mistakes here become frontend acceptance/rejection bugs.
  - Feature checking only diagnoses “not in a function” cases in this visible code; that asymmetry is worth verifying against the broader builtin pipeline.
- **Study notes:** this file is intentionally narrow. Read it as a validation matrix: builtin family -> checked argument index -> legal immediate range. LSX and LASX sections mirror each other closely.

## `sources/llvm-project/clang/lib/Sema/SemaM68k.cpp`

- **Purpose:** handles the M68k-specific `interrupt` attribute in semantic analysis.
- **Important symbols / configuration:**
  - `SemaM68k::handleInterruptAttr`: validates attribute shape and attaches semantic attrs.
  - Requires exactly one argument, requires that argument to be an integer constant expression, then bounds-checks it.
  - Accepted values are even numbers in `[0, 30]`; invalid values trigger `err_attribute_argument_out_of_bounds`.
  - On success, adds `M68kInterruptAttr` and an implicit `UsedAttr`.
- **Dependencies:** uses AST attrs / decls (`M68kInterruptAttr`, `UsedAttr`), `ParsedAttr`, `Expr::getIntegerConstantExpr`, and Sema diagnostics.
- **Integration role:** architecture hook for declaration attribute processing; converts parsed attribute syntax into AST attributes that later codegen / backend stages can consume.
- **Risks / sharp edges:**
  - There is an explicit `FIXME` noting missing function-type validation (`void ()(void)` expectation is not enforced here).
  - `getLimitedValue(255)` truncates before later checks; current bounds make that acceptable, but it is still a detail worth remembering.
  - Behavior is attribute-only; no deeper semantic compatibility checks are visible in this file.
- **Study notes:** the logic is straightforward: arity check -> expression kind check -> ICE evaluation -> even/range validation -> attach attrs. The implicit `UsedAttr` is an important side effect.
