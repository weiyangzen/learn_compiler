## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.h`
Purpose: declares `clang::CodeGen::CGDebugInfo`, the central Clang CodeGen-side builder for LLVM debug metadata. It owns compile-unit state, file/type/subprogram caches, current source location state, lexical-scope state, and APIs for emitting variable/function/type/import/call-site metadata into LLVM IR.

Important symbols/configuration:
- Core state: `CodeGenModule &CGM`, `llvm::DIBuilder DBuilder`, `llvm::DICompileUnit *TheCU`, `DebugKind`, `DebugTypeExtRefs`.
- Location/scope tracking: `CurLoc`, `CurLocFile`, `CurLocLine`, `CurLocColumn`, `CurInlinedAt`, `LexicalBlockStack`, `RegionMap`, `FnBeginRegionCount`.
- Type/debug caches: `TypeCache`, `SizeExprCache`, Objective-C caches, `ModuleCache`, `ReplaceMap`, `FwdDeclReplaceMap`, `DIFileCache`, `SPCache`, declaration/namespace/static-member caches.
- VLA/coroutine/key-instruction support: `registerVLASizeExpression`, `CoroutineParameterMappings`, `ParamDbgMappings`, `KeyInstructionsInfo`.
- Major emission APIs: `emitFunctionStart/End`, `EmitFunctionDecl`, `EmitDeclareOfAutoVariable`, `EmitDeclareOfArgVariable`, `EmitGlobalVariable`, `EmitUsing*`, `EmitImportDecl`, `getOrCreate*Type`, `completeType/completeClass`, `CreateTrapFailureMessageFor`, source-atom APIs.
- RAII helpers in this header: `ApplyDebugLocation`, `ApplyInlineDebugLocation`, `SanitizerDebugLocation`.

Dependencies:
- Clang AST/source model: `Decl*`, `Type*`, `SourceLocation`, `ModuleMap`, template args, ObjC/C++ record declarations.
- LLVM debug metadata APIs: `llvm::DIBuilder`, `DIType`, `DISubprogram`, `DILocation`, `DINodeArray`, `TrackingMDRef`.
- CodeGen integration points: `CodeGenModule`, `CodeGenFunction`, `CGBuilderTy`, block/coroutine/sanitizer helpers.

Integration role:
- Sits between Clang AST semantics and LLVM debug metadata emission.
- Provides the per-function hooks used by `CGDecl.cpp` / `CGDeclCXX.cpp` for locals, args, globals, synthetic frames, and debug locations.
- Encapsulates ABI- and language-specific type lowering for debug info without exposing LLVM metadata construction details to the rest of CodeGen.

Risks:
- Highly stateful: wrong `CurLoc` / `CurInlinedAt` / lexical stack balance can misattribute many instructions.
- Cache replacement paths (`ReplaceMap`, forward decl RAUW) imply deferred mutation; ordering bugs can leave incomplete or stale metadata.
- Many specialized type-entry points increase coverage burden across ObjC, C++, OpenCL, HLSL, WebAssembly, AMDGPU.
- Source-atom metadata and synthetic inline frames affect profiling/sanitizer symbolization and are easy to misuse if locations are absent.

Study notes:
- Read this as the public contract for all debug emission in Clang CodeGen.
- The overload set around `CreateType` and `getOrCreate*Type` defines the main type-lowering surface.
- The RAII helpers matter: much of correctness depends on scoped save/restore rather than direct mutation.

## `sources/llvm-project/clang/lib/CodeGen/CGDecl.cpp`
Purpose: implements function-scope declaration codegen for Clang. This file handles local/static variable emission, auto-var allocation and initialization, parameter lowering, cleanup registration, lifetime/fake-use intrinsics, ARC lifetime behavior, VLA handling, and some OpenMP/OpenACC declaration hooks.

Important symbols/configuration:
- Dispatch entry points: `CodeGenFunction::EmitDecl`, `EmitVarDecl`, `EmitAutoVarDecl`, `EmitParmDecl`.
- Static local path: `getStaticDeclName`, `CodeGenModule::getOrCreateStaticVarDecl`, `AddInitializerToStaticVarDecl`, `EmitStaticVarDecl`.
- Auto-var path: `EmitAutoVarAlloca`, `EmitAutoVarInit`, `EmitAutoVarCleanups`, `EmitExprAsInit`.
- Initialization strategy helpers: `emitStoresForConstant`, `emitStoresForZeroInit`, `emitStoresForPatternInit`, `emitStoresForInitAfterBZero`, `constWithPadding`, `replaceUndef`.
- Lifetime/liveness: `EmitLifetimeStart/End`, `EmitFakeUse`, `shouldExtendLifetime`, fake-use cleanup push sites.
- VLA/debug handling: `EmitAndRegisterVariableArrayDimensions`.
- ARC/ObjC handling: `EmitAutoVarWithLifetime`, `tryEmitARCCopyWeakInit`, `EmitNullabilityCheck`, ARC cleanup decisions inside `EmitScalarInit` and `EmitParmDecl`.
- Cleanup machinery in anonymous namespace: `DestroyObject`, `DestroyNRVOVariable*`, `CallStackRestore`, `KmpcAllocFree`, `ExtendGCLifetime`, `CallCleanupFunction`, plus partial-array cleanup classes.

Dependencies:
- CodeGen subsystems: `CGBlocks`, `CGCXXABI`, `CGCleanup`, `CGDebugInfo`, `CGOpenCLRuntime`, `CGOpenMPRuntime`, `CodeGenPGO`, `ConstantEmitter`, `EHScopeStack`.
- AST and semantic info: storage duration, attributes, destruction kinds, OpenMP/OpenACC decl nodes, ObjC lifetimes, trivial-auto-var-init config.
- LLVM IR builders/intrinsics: `GlobalVariable`, `memcpy/memset`, `lifetime_start/end`, `fake_use`, stack save/restore.

Integration role:
- This is the main bridge from local `Decl` AST nodes to concrete stack/global storage and cleanup IR.
- Feeds debug info via `CGDebugInfo` for locals, params, VLAs, and static locals.
- Coordinates with target/runtime layers for OpenCL local vars, OpenMP shared allocations, CUDA shared vars, ARC runtime calls, and sanitizer metadata.

Risks:
- Many behavior gates depend on language/target options (`OpenMP`, `CUDA`, `OpenCL`, ARC, `TrivialAutoVarInit`, reduced debug info); regressions can be mode-specific.
- Cleanup correctness is subtle: NRVO flags, byref forwarding, partial-array destruction, EH-vs-normal cleanup choice, and deferred deactivation all interact.
- Constant-init lowering has multiple heuristics (`bzero`, `memset`, split stores, memcpy from private global); mistakes can affect padding, volatility, code size, or semantics.
- `EmitAutoVarInit` must preserve C/C++ initialization rules while also honoring auto-init hardening; self-reference and capture analysis are approximate and security-relevant.
- OpenMP allocate-address-space rewriting mutates existing globals in place after use replacement, which is fragile.

Study notes:
- The file is easiest to understand as three pipelines: local statics, automatic locals, and parameters.
- Follow `AutoVarEmission` through allocation, init, then cleanup; most feature interactions land there.
- The helper predicates (`isAccessedBy`, `isCapturedBy`, `isTrivialInitializer`) explain many special-case branches.

## `sources/llvm-project/clang/lib/CodeGen/CGDeclCXX.cpp`
Purpose: implements C++-specific declaration codegen around global/static initialization and destruction. It generates per-variable init functions, TU/module init aggregators, cleanup/dtor registration, guarded init branches, and helper stubs for `atexit`/TLS destructor registration.

Important symbols/configuration:
- Per-variable init/destroy helpers: `EmitDeclInit`, `EmitDeclDestroy`, `EmitDeclInvariant`, `EmitCXXGlobalVarDeclInit`, `EmitCXXGuardedInit`.
- Registration helpers: `createAtExitStub`, `createTLSAtExitStub`, `registerGlobalDtorWithAtExit`, `registerGlobalDtorWithLLVM`, `unregisterGlobalDtorWithUnAtExit`.
- Function factories: `CreateGlobalInitOrCleanUpFunction`, `EmitPointerToInitFunc`.
- Global init orchestration: `EmitCXXGlobalVarDeclInitFunc`, `EmitCXXThreadLocalInitFunc`, `EmitCXXModuleInitFunc`, `EmitCXXGlobalInitFunc`, `EmitCXXGlobalCleanUpFunc`.
- CodeGenFunction emitters: `GenerateCXXGlobalVarDeclInitFunc`, `GenerateCXXGlobalInitFunc`, `GenerateCXXGlobalCleanUpFunc`, `generateDestroyHelper`.
- Priority/name helpers: `getTransformedFileName`, `getPrioritySuffix`.
- Guarded branch weighting: `EmitCXXGuardedInitBranch` uses different expected frequencies for TLS vs local guards.

Dependencies:
- C++ ABI layer: `CGCXXABI` drives guarded init, destructor registration, module initializer mangling, `this`-return compatibility.
- ObjC/OpenMP/OpenCL/HIP/CUDA hooks: ARC autorelease pool around global init functions, OpenMP threadprivate init emission, OpenCL kernel conversion for init functions, HIP/CUDA device-init calling conventions.
- LLVM IR/runtime linkage: synthesized helper functions, `llvm.global_ctors` / dtors equivalents, COMDAT selection, function attributes, sanitizer function attrs.

Integration role:
- Converts static storage C++ semantics into concrete runtime entry points and registration artifacts.
- Sits above `CGDecl.cpp`’s static-local mechanics and below ABI/runtime lowering.
- Handles TU-wide and module-wide ordering/aggregation, including C++20 named-module initializer dependencies.

Risks:
- Initialization ordering is explicitly nuanced: priority buckets, lex order, COMDAT-based vague linkage behavior, and named-module import ordering all matter.
- The comments note a conformance gap: inline global source-order init is not fully guaranteed when using `llvm.global_ctors`.
- Destructor registration depends on ABI signature compatibility and address-space handling; mismatches fall back to helper functions or null arguments in OpenCL cases.
- Device modes special-case away some initialization or retag init functions as kernels; target-specific regressions are plausible.
- Guard variables are used for weak/linkonce/TLS template cases; incorrect guarding would cause double-init or skipped init.

Study notes:
- Read this file as “how Clang lowers C++ static lifetime semantics into helper functions plus registration.”
- Separate the layers: per-variable init, grouped init functions, then module/TU aggregation.
- The comments around COMDAT/vague linkage and C++20 modules are especially important for linker-visible behavior.
