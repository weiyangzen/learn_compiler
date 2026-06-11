## `sources/llvm-project/clang/include/clang/Sema/SemaAMDGPU.h`
- Purpose: target-specific semantic analysis front-end for AMDGPU builtins and attributes, layered on `SemaBase`.
- Important symbols: `CheckAMDGCNBuiltinFunctionCall`, atomic-order validators, DPP/coop atomic checks, attribute creators/adders for `amdgpu_flat_work_group_size`, `amdgpu_waves_per_eu`, `amdgpu_max_num_work_groups`, and predicate expansion helpers like `ExpandAMDGPUPredicateBuiltIn`.
- State/dependencies: keeps `ExpandedPredicates` and `PotentiallyUnguardedBuiltinUsers` in `llvm::SmallPtrSet`; depends on Clang AST decl/expr nodes plus parsed attribute plumbing.
- Integration/risk/study notes: this header shows Sema tracks both correctness and UX diagnostics for AMDGPU feature guards; mutable per-Sema sets mean correctness depends on consistent expression/function identity and on later diagnostic passes calling `DiagnoseUnguardedBuiltinUsage`.

## `sources/llvm-project/clang/include/clang/Sema/SemaARM.h`
- Purpose: ARM/AArch64 semantic checker for builtin calls, immediates, target-version attributes, alias attributes, interrupt-like attrs, and SVE/SME type compatibility.
- Important symbols: `ArmStreamingType`, builtin check entrypoints for Neon/MVE/SVE/SME/CDE/AArch64, immediate-check helpers using `tuple` ranges, alias validators, `checkTargetVersionAttr`, `checkTargetClonesAttr`, and `checkSVETypeSupport`.
- Dependencies: directly depends on `TargetInfo`, `QualType`, `StringRef`, `SmallVectorImpl`, `StringMap<bool>` feature maps, and parsed attributes.
- Integration/risk/study notes: the API surface is broad and policy-heavy, so behavior is split between ISA-specific argument validation and attribute normalization; the main risk is duplicated or drifting rules across similar builtin families and streaming-mode checks.

## `sources/llvm-project/clang/include/clang/Sema/SemaAVR.h`
- Purpose: minimal AVR target hook for semantic handling of target attributes.
- Important symbols: `handleInterruptAttr` and `handleSignalAttr`.
- Dependencies: inherits from `SemaBase` and only needs forward-declared `Decl`/`ParsedAttr`.
- Integration/risk/study notes: this is a very thin adapter; most interesting behavior is in implementation and diagnostics policy, not visible here.

## `sources/llvm-project/clang/include/clang/Sema/SemaBPF.h`
- Purpose: BPF semantic support for builtin checking and preserve-access-index style metadata handling.
- Important symbols: `CheckBPFBuiltinFunctionCall`, `handlePreserveAIRecord`, `handlePreserveAccessIndexAttr`.
- Dependencies: `RecordDecl`, `CallExpr`, `Decl`, and parsed attributes via `SemaBase`.
- Integration/risk/study notes: the record-level hook suggests BPF semantics affect debug/CO-RE style type layout preservation, not just function calls; callers must route both declaration and builtin paths through this helper.

## `sources/llvm-project/clang/include/clang/Sema/SemaBase.h`
- Purpose: shared semantic-analysis utility base used by `Sema` subcomponents; centralizes access to `Sema`, diagnostics, AST context, and deferred-diagnostic machinery.
- Important symbols: `SemaRef`, `ImmediateDiagBuilder`, `SemaDiagnosticBuilder`, `Diag`, `DiagCompat`, `PDiag`, and `DeferredDiagnosticsType`.
- Dependencies: ties together Clang AST/diagnostic/source abstractions plus `llvm::DenseMap`, `std::optional`, and result wrappers like `ExprResult`, `StmtResult`, `TypeResult`, `DeclResult`.
- Integration role: this is the core contract that lets specialized sema modules emit immediate or deferred diagnostics without depending on full `Sema` internals.
- Risks/study notes: `SemaDiagnosticBuilder` encodes nontrivial lifetime/state invariants with mutually exclusive `ImmediateDiag` vs `PartialDiagId`; the overloaded conversions to error-result types are convenient but easy to misuse when control flow is unclear.

## `sources/llvm-project/clang/include/clang/Sema/SemaCUDA.h`
- Purpose: CUDA/HIP semantic analysis layer for host/device targeting, deferred wrong-side call diagnostics, lambda/device attribute inference, launch syntax, and target-aware overload resolution.
- Important symbols: `DiagIfDeviceCode`, `DiagIfHostCode`, `IdentifyTarget` overloads, `CUDAVariableTarget`, `CUDAFunctionPreference`, `CheckCall`, `maybeAddHostDeviceAttrs`, `SetLambdaAttrs`, `inferTargetForImplicitSpecialMember`, and launch-helper name getters.
- State/dependencies: stores `LocsWithCUDACallDiags`, inverse call graph `DeviceKnownEmittedFns`, current global CUDA context `CurCUDATargetCtx`, and `ForceHostDeviceDepth`; extends hashing through a `DenseMapInfo` specialization for `FunctionDeclAndLoc`.
- Integration role: this module bridges parse-time attributes, semantic legality, and codegen reachability; it is where CUDA’s “allowed if never emitted” rule is modeled.
- Risks/study notes: the deferred-diagnostic model is subtle and correctness depends on stable canonical declarations plus call-site locations; duplicated host/device inference across normal functions, globals, lambdas, and implicit special members is an area to study carefully.

## `sources/llvm-project/clang/include/clang/Sema/SemaCodeCompletion.h`
- Purpose: large code-completion service surface for parser/sema integration across C/C++, ObjC, preprocessor, templates, modules, and signature help.
- Important symbols: `CodeCompleter`, `HeuristicResolver Resolver`, `ParserCompletionContext`, dozens of `CodeComplete*` entrypoints, and signature-help producers like `ProduceCallSignatureHelp` and `ProduceTemplateArgumentSignatureHelp`.
- Dependencies: heavy on AST type/expr APIs, parser data structures (`DeclSpec`, `Declarator`, `Designation`, `LambdaIntroducer`), module loading, and completion result allocators/consumers.
- Integration role: this class is the semantic side of interactive tooling, consuming parser position/context and emitting ranked completion/signature candidates.
- Risks/study notes: the API is intentionally wide and stateful; behavior likely depends on precise parser context enums and preferred-type propagation, so tests around ambiguous or recovery states are important.

## `sources/llvm-project/clang/include/clang/Sema/SemaConcept.h`
- Purpose: semantic representation and subsumption logic for C++ constraints/concepts, including normalization, parameter mapping, fold-expanded constraints, and CNF/DNF-based subsumption checks.
- Important symbols: `NormalizedConstraint` union layout, subclasses `CompoundConstraint`, `AtomicConstraint`, `FoldExpandedConstraint`, `ConceptIdConstraint`, `UnsubstitutedConstraintSatisfactionCacheResult`, and `SubsumptionChecker`.
- Dependencies: deep coupling to template/concept AST nodes, `ASTContext`, `TemplateArgumentLoc`, `SmallBitVector`, `FoldingSetNodeID`, and multiple dense maps for literal identity caches.
- Integration role: this header defines the in-memory semantic model that later concept satisfaction and overload ordering can reason about.
- Risks/study notes: manual tagged-union management and common-initial-sequence assumptions are delicate; `hasParameterMapping`/mapping arrays rely on exact invariants, and literal IDs are `uint16_t`, explicitly constraining scale.

## `sources/llvm-project/clang/include/clang/Sema/SemaConsumer.h`
- Purpose: AST consumer subtype for clients that need semantic-analysis callbacks in addition to generic AST consumption.
- Important symbols: virtual `InitializeSema`, `ForgetSema`, `anchor`, constructor flagging `ASTConsumer::SemaConsumer = true`, and `classof`.
- Dependencies: only `ASTConsumer` and forward-declared `Sema`.
- Integration/risk/study notes: this is a small RTTI/interface shim; the key design choice is using a boolean flag in `ASTConsumer` for `isa`-style detection instead of relying only on virtual APIs.

## `sources/llvm-project/clang/include/clang/Sema/SemaDiagnostic.h`
- Purpose: compatibility wrapper exposing semantic diagnostics by including `clang/Basic/DiagnosticSema.h`.
- Important symbols: none beyond the include guard and re-export include.
- Dependencies: `DiagnosticSema.h`.
- Integration/risk/study notes: this is effectively an API-stability/convenience header; there is no logic here.

## `sources/llvm-project/clang/include/clang/Sema/SemaDirectX.h`
- Purpose: DirectX-specific semantic checking hook for builtin functions.
- Important symbols: `CheckDirectXBuiltinFunctionCall`.
- Dependencies: `CallExpr` and `SemaBase`.
- Integration/risk/study notes: very narrow surface; likely paired with HLSL/DirectX target support elsewhere, but only builtin-call validation is exposed here.

## `sources/llvm-project/clang/include/clang/Sema/SemaFixItUtils.h`
- Purpose: helper utilities for generating fix-it hints for type-conversion or overload-mismatch diagnostics.
- Important symbols: `OverloadFixItKind`, `ConversionFixItGenerator`, `compareTypesSimple`, `Hints`, `NumConversionsFixed`, `Kind`, `CompareTypes`, and `tryToFixConversion`.
- Dependencies: Clang expr/type APIs, `FixItHint`, and `Sema`; stores state in `std::vector`.
- Integration role: reusable diagnostic utility, likely called from overload resolution/type-checking code to attach machine-applicable edits.
- Risks/study notes: `Kind` only records the first applied fix kind, so multi-conversion scenarios may lose detail; `CompareTypes` as a raw function pointer keeps it lightweight but limits richer policy injection.

## `sources/llvm-project/clang/include/clang/Sema/SemaHLSL.h`
- Purpose: major HLSL semantic-analysis module covering buffers, shader entry attributes, root signatures, resource typing/binding, semantic annotations, ABI compatibility, and HLSL-specific conversions.
- Important symbols: `CreateHLSLAttributedResourceType`, `DeclBindingInfo`, `ResourceBindings`, many `merge*Attr`/`handle*Attr` methods, `CheckEntryPoint`, `CheckBuiltinFunctionCall`, resource conversion helpers, root-signature APIs, semantic flattening structs, and implicit binding sequencing.
- Dependencies: extensive AST attr/type infrastructure, `llvm::dxil::ResourceClass`, HLSL root-signature types, `DenseMap`, `SmallVector`, `StringSet`, and `Triple::EnvironmentType`.
- Integration role: this is both a declaration-attribute processor and a shader semantic validator; it tracks global/local resource bindings and stage/semantic correctness across the whole translation unit.
- Risks/study notes: this class owns significant mutable state (`Bindings`, `Assigns`, `DefaultCBufferDecls`, unpopulated type locs, semantic contexts), so ordering of semantic actions matters; resource binding inference and semantic flattening look like the highest-complexity areas.

## `sources/llvm-project/clang/include/clang/Sema/SemaHexagon.h`
- Purpose: Hexagon target-specific builtin semantic checker.
- Important symbols: `CheckHexagonBuiltinFunctionCall` and `CheckHexagonBuiltinArgument`.
- Dependencies: `CallExpr` and `SemaBase`.
- Integration/risk/study notes: split between whole-call and argument-only validation, indicating some diagnostics are reused or staged.

## `sources/llvm-project/clang/include/clang/Sema/SemaInternal.h`
- Purpose: internal helper header for Sema implementation, mixing convenience predicates with typo-correction support and CUDA-mode filtering.
- Important symbols: `FTIHasSingleVoidParameter`, `FTIHasNonVoidParameters`, `DeclAttrsMatchCUDAMode`, `getDLLAttr`, `getDepthAndIndex` overloads, and the large `TypoCorrectionConsumer` class with nested `NamespaceSpecifierSet`.
- Dependencies: pulls in full `Sema.h`, `Lookup.h`, template AST, diagnostics, `TypoCorrection`, scope/specifier data, STL maps, and LLVM containers.
- Integration role: this is a private implementation surface rather than a public semantic subsystem; it packages recurring low-level queries plus the state machine for typo candidate collection and validation.
- Risks/study notes: `TypoCorrectionConsumer` is complex and stateful, with edit-distance maps, qualified-lookup fallback, saved stream positions, and namespace-specifier generation; this is a likely hotspot for subtle recovery behavior and performance tradeoffs.

## `sources/llvm-project/clang/include/clang/Sema/SemaLambda.h`
- Purpose: lambda-specific semantic helper declarations.
- Important symbols: `getStackIndexOfNearestEnclosingCaptureCapableLambda`.
- Dependencies: `ASTLambda.h`, `ArrayRef`, `UnsignedOrNone`, forward-declared `FunctionScopeInfo`, `ValueDecl`, and `Sema`.
- Integration/risk/study notes: the helper operates on Sema’s function-scope stack and capture rules; correctness depends on precise interpretation of “capture-capable” across nested lambdas.

## `sources/llvm-project/clang/include/clang/Sema/SemaLoongArch.h`
- Purpose: LoongArch target semantic checker for builtin calls.
- Important symbols: `CheckLoongArchBuiltinFunctionCall`.
- Dependencies: `TargetInfo`, `CallExpr`, `SemaBase`.
- Integration/risk/study notes: target info is explicit here, so builtin validation likely depends on CPU/feature configuration rather than just builtin ID shape.

## `sources/llvm-project/clang/include/clang/Sema/SemaM68k.h`
- Purpose: M68k target attribute handling.
- Important symbols: `handleInterruptAttr`.
- Dependencies: `Decl`, `ParsedAttr`, `SemaBase`.
- Integration/risk/study notes: single-purpose API; semantic coverage for this target is intentionally narrow in this header.

## `sources/llvm-project/clang/include/clang/Sema/SemaMIPS.h`
- Purpose: MIPS target semantic checker for builtin calls, builtin CPU queries, argument validation, and interrupt attributes.
- Important symbols: `CheckMipsBuiltinFunctionCall`, `CheckMipsBuiltinCpu`, `CheckMipsBuiltinArgument`, `handleInterruptAttr`.
- Dependencies: `TargetInfo`, `CallExpr`, `ParsedAttr`, `SemaBase`.
- Integration/risk/study notes: the separate CPU-query checker suggests builtins expose target-feature introspection semantics in addition to instruction-like intrinsics.

## `sources/llvm-project/clang/include/clang/Sema/SemaMSP430.h`
- Purpose: MSP430 target attribute handling.
- Important symbols: `handleInterruptAttr`.
- Dependencies: `Decl`, `ParsedAttr`, `SemaBase`.
- Integration/risk/study notes: another thin target adapter; behavior is entirely in downstream implementation.

## `sources/llvm-project/clang/include/clang/Sema/SemaNVPTX.h`
- Purpose: NVPTX target-specific builtin semantic checker.
- Important symbols: `CheckNVPTXBuiltinFunctionCall`.
- Dependencies: `TargetInfo`, `CallExpr`, `SemaBase`.
- Integration/risk/study notes: NVPTX is handled separately from broader CUDA semantics; this split likely keeps target builtin argument rules distinct from host/device call legality.

## `sources/llvm-project/clang/include/clang/Sema/SemaObjC.h`
- Purpose: very large Objective-C semantic-analysis subsystem covering statements, declarations, expressions, ARC/bridging, properties, global method pools, attributes, protocol/type-argument syntax, and diagnostics.
- Important symbols: `SemaObjC` itself, `MethodPool`, `ReferencedSelectors`, `ObjCContainerKind`, numerous `ActOn*` builders, message-send builders/checkers, ARC conversion helpers, property synthesis/diagnostics, and many ObjC-specific attribute handlers.
- Dependencies: deep coupling to ObjC AST nodes, selectors, `NSAPI`, `Sema`, lookup/redeclaration machinery, ownership/result types, and several LLVM containers.
- Integration role: this is effectively a sema subsystem of its own, spanning parser actions, name lookup, method/type checking, ARC lifetime rules, literal lowering, and property synthesis policy.
- Risks/study notes: the header exposes extensive mutable global-ish state such as selector/method pools and cached Foundation declarations; message resolution, ARC bridging, and property synthesis are high-complexity areas where state ordering and diagnostic quality matter.

## `sources/llvm-project/clang/include/clang/Sema/SemaOpenACC.h`
- Purpose: OpenACC semantic-analysis engine for directives, clauses, loop-form validation, reductions, routine declarations, and construct nesting/state rules.
- Important symbols: `SemaOpenACC`, RAII helpers `LoopInConstructRAII` and `AssociatedStmtRAII`, `ForStmtBeginChecker`, parsed-clause wrapper `OpenACCParsedClause`, construct/loop/cache/reduction tracking structs, and many `ActOn*` directive/statement hooks.
- Dependencies: OpenACC AST clause/stmt types, source locations, `APSInt`, `variant`, `optional`, `DenseMap`, `SmallVector`, and standard Clang declaration/statement ownership wrappers.
- Integration role: this module is highly stateful because OpenACC semantics span parse-time clause collection, nested-loop traversal, end-of-TU checks, and legality rules that depend on surrounding constructs.
- Risks/study notes: the internal state machine is the main story here; collapse/tile depth tracking, cache parsing flags, routine-reference deferral, and loop-clause restrictions all depend on careful RAII restoration and on distinguishing parse-time vs instantiation-time checks.

## `sources/llvm-project/clang/include/clang/Sema/SemaOpenCL.h`
- Purpose: OpenCL semantic checker for attributes and several builtin families, especially pipes, address-space conversions, enqueue-kernel calls, and NDRange/block interactions.
- Important symbols: `handleNoSVMAttr`, `handleAccessAttr`, `handleSubGroupSize`, `checkBuiltinRWPipe`, `checkBuiltinReserveRWPipe`, `checkBuiltinCommitRWPipe`, `checkBuiltinPipePackets`, `checkBuiltinToAddr`, `checkBuiltinEnqueueKernel`, `checkBuiltinKernelWorkGroupSize`, `checkBuiltinNDRangeAndBlock`.
- Dependencies: `CallExpr`, `Decl`, `ParsedAttr`, and `SemaBase`.
- Integration/risk/study notes: the API aligns closely with OpenCL spec sections cited in comments, so this layer is spec-driven; the main risk is complex overload/argument-shape validation for builtins like `enqueue_kernel` that have multiple legal signatures.
