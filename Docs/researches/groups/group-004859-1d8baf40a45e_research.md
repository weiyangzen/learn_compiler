## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenClass.cpp`
Purpose: C++ class/structor emission for CIR. This file covers constructor prologues, member/base initialization, vtable setup, destructor cleanup scheduling, member-pointer addressing, array construction/destruction helpers, lambda forwarding, and base/derived pointer adjustment.

- Important symbols: `CIRGenModule::getMinimumClassObjectSize`, `CIRGenFunction::emitCtorPrologue`, `emitBaseInitializer`, `emitMemberInitializer`, `initializeVTablePointer(s)`, `getVTablePointers`, `emitCXXConstructorCall` overloads, `emitDelegatingCXXConstructorCall`, `enterDtorCleanups`, `getAddressOfBaseClass`, `getAddressOfDerivedClass`, `getVTablePtr`.
- Key helper cleanups/visitors: `CallBaseDtor`, `CallDelegatingCtorDtor`, `CallDtorDelete`, `DestroyField`, `DynamicThisUseChecker`. These tie class codegen into `EHScopeStack`.
- Dependencies: `CIRGenCXXABI` for ABI-specific structor/vtable/VTT work, AST layout queries (`ASTRecordLayout`, base/vbase offsets), CIR ops like `cir::VTableGetVPtrOp`, `cir::ArrayCtor`, `cir::ArrayDtor`, `cir::PtrStrideOp`.
- Integration role: central bridge from Clang C++ AST semantics into higher-level CIR structor/object-lifetime ops. It deliberately preserves explicit construction/destruction instead of eagerly lowering to memcpy/loops in several cases.
- Configuration-sensitive behavior: exceptions gate cleanup pushes; `StrictVTablePointers`, `OptimizationLevel`, `WholeProgramVTables`, `VirtualFunctionElimination`, `RelativeCXXABIVTables`, constructor-variant ABI support all change emitted paths.
- Visible design choice: CIR prefers explicit object construction over classic LLVM CodeGen memcpy shortcuts; array ctor/dtor emission is represented structurally and expected to lower later.
- Risks: many `MissingFeatures`/`errorNYI` gates around VTT parameters, MS ABI, strict-vptr laundering, sanitizers, trivial ctor/dtor lowering, ARC, address spaces, debug info, and inherited/delegating edge cases. Behavior is intentionally incomplete for several ABI-sensitive paths.
- Study notes: trace three flows first: constructor prologue (`emitCtorPrologue`), vptr init (`getVTablePointers` + `initializeVTablePointer`), and destructor cleanup stacking (`enterDtorCleanups`). Those define most class lifetime semantics here.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.cpp`
Purpose: implementation of cleanup bookkeeping and emission. It maps scope-exit semantics onto `cir.cleanup.scope` regions and coordinates deferred cleanups for conditional expressions and full-expression boundaries.

- Important symbols: `emitCXXTemporary`, `createCleanupActiveFlag`, `initFullExprCleanupWithFlag`, `FullExprCleanupScope::{FullExprCleanupScope, exit}`, `EHScopeStack::{allocate,deallocate,pushCleanup,popCleanup,requiresCatchOrCleanup}`, `deactivateCleanupBlock`, `popCleanupBlock`, `popCleanupBlocks`.
- Key mechanism: ternary expressions are detected by `ConditionalEvaluationFinder`; only those create deferred conditional cleanups. Logical `&&/||` are explicitly documented as handled elsewhere.
- Cleanup-region model: `pushCleanup` constructs `cir::CleanupScopeOp` with body and cleanup regions; `popCleanupBlock` fills cleanup region later and conditionally guards it with an active flag when early exits can branch through the cleanup.
- Hoisting logic: `hoistAllocaOutOfCleanupScope` moves allocas and cast chains out of a cleanup body region so sibling cleanup regions can legally reference them.
- Dependencies: `CIRGenFunction`, `EHCleanupScope` from the header, CIR ops `CleanupScopeOp`, `IfOp`, `YieldOp`, plus language options for exception-enabled vs normal-only cleanup kinds.
- Integration role: shared infrastructure underneath local-variable destruction, temporaries, catch/end-catch cleanup, coroutine delete cleanup, and constructor/destructor EH cleanup paths.
- Risks: several semantics differ from classic CFG-based cleanup lowering and rely on structured-control-flow postpasses; correctness depends on later flattening/canonicalization. There are NYI gaps for lifetime markers and SEH-related cleanup behavior.
- Study notes: `popCleanupBlock` is the core routine to read slowly; it explains CIR’s structured equivalent of classic “branch-through cleanup” logic.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.h`
Purpose: declarations for cleanup/EH scope abstractions used by CIRGen.

- Important symbols: `CatchTypeInfo`, `EHScope`, `EHCleanupScope`, `EHScopeStack::iterator`, `EHPersonality`.
- `EHScope` models high-level protected scopes with kind tags (`Cleanup`, `Terminate`, `Filter`), enclosing EH linkage, and `scopeMayThrow`.
- `EHCleanupScope` extends that with normal/EH cleanup flags, activation state, optional `activeFlag`, enclosing normal cleanup link, cleanup payload size, and attached `cir::CleanupScopeOp`.
- Bitfields are compact and semantically important: `isNormalCleanup`, `isEHCleanup`, `isActive`, `testFlagInNormalCleanup`, `testFlagInEHCleanup`, `cleanupSize`.
- `EHScopeStack::iterator` walks a raw storage buffer; cleanup sizes are part of iterator correctness and ABI-like layout inside the scope stack.
- `EHPersonality` centralizes exception personality selection and identity checks (`usesFuncletPads`, `isMSVCPersonality`, `isWasmPersonality`).
- Integration role: this header is the contract between cleanup producers in CIRGenFunction and the storage/emission machinery implemented in `CIRGenCleanup.cpp` and exception handling in `CIRGenException.cpp`.
- Risks: `Filter` and `Terminate` iterator cases are currently `llvm_unreachable`; `EHCleanupScope::destroy`/`markEmitted` are placeholders; behavior depends on raw-buffer lifetime discipline rather than ordinary C++ destructors.
- Study notes: understand the active-flag fields before reading cleanup emission sites; they explain why some cleanups survive deactivation for early-exit paths.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenConstantEmitter.h`
Purpose: declaration of a helper that tries to materialize initializers and constant expressions as CIR attributes / `cir::ConstantOp`-compatible data.

- Important symbols: `ConstantEmitter`, `tryEmitForInitializer`, `emitForInitializer`, `finalize`, `emitForMemory`, `emitNullForMemory`, `tryEmitAbstractForInitializer`, `emitAbstract`, `tryEmitConstantExpr`, and internal `tryEmitPrivate*` helpers.
- State model: supports “abstract” vs non-abstract emission, tracks constant-context mode, and in debug builds asserts initialization/finalization/failure sequencing.
- Dependencies: `CIRGenModule` always, optional `CIRGenFunction` when contextual references may appear. Result types are MLIR attributes rather than fully emitted ops.
- Integration role: used by declaration codegen to decide whether local/static initializers can become direct constant stores/global initializers, while preserving fallback to explicit CIR expression emission when needed.
- Visible design choice: comments explicitly say CIR will often refuse to fold cases that classic LLVM CodeGen would lower away, in order to keep constructor/object semantics visible to later CIR passes.
- Risks: implementation is elsewhere; from this header alone, many behaviors depend on callers honoring “abstract emission must be discard-safe” rules. Misuse could force finalization-sensitive state into contexts that expect pure constants.
- Study notes: pair this with `CIRGenDecl.cpp`; that file shows the practical threshold where constant emission is accepted vs abandoned.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCoroutine.cpp`
Purpose: coroutine lowering into high-level CIR coroutine/await operations plus coroutine builtin calls.

- Important symbols: private `CGCoroData`, `emitCoroutineBody`, `emitCoroIDBuiltinCall`, `emitCoroAllocBuiltinCall`, `emitCoroBeginBuiltinCall`, `emitCoroEndBuiltinCall`, `emitCoroFreeBuiltin`, `emitCoawaitExpr`, `emitCoyieldExpr`, `emitCoreturnStmt`, `emitCoroutineFrame`.
- Coroutine state tracked here: current await kind, builtin `coro.id` call, `coro.begin` result, `co_return` count, optional exception handler stmt, and last `coro.free` call for delete emission.
- RAII helpers: `ParamReferenceReplacerRAII` rewrites parameter references to parameter-copy locals; `CallCoroDelete` pushes deallocation cleanup that post-processes emitted dealloc code around `coro.free`.
- CIR ops used: `cir::CoroBodyOp`, `cir::AwaitOp`, `cir::CoReturnOp`, plus generic `cir::IfOp`/`YieldOp`. Lowering is intentionally structural rather than direct LLVM coroutine intrinsic sequencing.
- Integration role: translates `CoroutineBodyStmt` and suspend expressions into CIR constructs while preserving promise initialization ordering and cleanup behavior.
- Configuration/semantic constraints: function is marked coroutine on the `cir::FuncOp`; allocation and initial suspend are emitted before user body; final suspend is conditioned on fallthrough/coreturn tracking.
- Risks: many NYI paths remain, including alloc-failure return handling, exceptions in coroutines, `await_suspend` veto, aggregate resume results, and general `emitCoroutineFrame`. There is also a suspicious local comment/logic mismatch around `canFallthrough`.
- Study notes: read `emitCoroutineBody` first, then `emitSuspendExpression`; those two define nearly all observable coroutine structure.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDecl.cpp`
Purpose: declaration emission for locals/statics, including allocas, initializer strategy, destructor cleanup registration, stack restore for VLAs, and generic `emitDecl` dispatch.

- Important symbols: `emitAutoVarAlloca`, `isTrivialInitializer`, `emitAutoVarInit`, `emitAutoVarCleanups`, `emitVarDecl`, `getOrCreateStaticVarDecl`, `createUnnamedGlobalFrom`, `addInitializerToStaticVarDecl`, `emitStaticVarDecl`, `emitExprAsInit`, `emitAutoVarTypeCleanup`, `emitDestroy`, `emitArrayDestroy`, `pushDestroy*`, `pushIrregularPartialArrayCleanup`.
- Local variable strategy: fixed-size locals become entry-block allocas unless NRVO reuses `returnValue`; VLAs trigger `stacksave` and a normal cleanup via `CallStackRestore`.
- Initializer strategy: trivial default constructors can be skipped; constants may become attributes/stores through `ConstantEmitter`; otherwise explicit expression/aggregate emission is used to preserve CIR-level ctor calls.
- Cleanup helpers defined here: `DestroyObject`, `DestroyNRVOVariableCXX`, `CallStackRestore`, `IrregularPartialArrayDestroy`. These are pushed onto `EHScopeStack` for normal/EH lifetime behavior.
- Static/global handling: `getOrCreateStaticVarDecl` builds `cir::GlobalOp`, applies linkage/TLS/comdat/visibility, and `addInitializerToStaticVarDecl` either installs a constant initializer or routes C++ dynamic init through guarded init.
- Dependencies: `CIRGenCleanup`, `CIRGenConstantEmitter`, AST decl/type queries, CIR global/alloca/store ops, language options like trivial auto var init.
- Integration role: this is the main local/global variable lifetime hub; many higher-level features depend on its ability to allocate storage, initialize it, and register destruction cleanly.
- Risks: extensive NYI coverage for address spaces, byref capture, many constant/global cases, OpenMP/CUDA/debug/sanitizer paths, non-C++ destruction kinds, and some decomposition/VLA cases. Static global rewriting after initializer type mismatch is delicate.
- Study notes: the most useful path is `emitVarDecl -> emitAutoVarAlloca -> emitAutoVarInit -> emitAutoVarCleanups`; it shows CIRGen’s full local-variable lifecycle.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclCXX.cpp`
Purpose: C++-specific declaration support around guarded initialization of static locals and thread-local wrapper/init metadata.

- Important symbols: `emitCXXGuardedInit`, `setGlobalTlsReferences`, `emitCXXGlobalVarDeclInitFunc`.
- `emitCXXGuardedInit` computes the mangled guard variable name through the ABI mangle context, stores it as `StaticLocalGuardAttr` on the `cir::GlobalOp`, and delegates actual init/dtor-region emission to module-level static-local init handling.
- TLS support: `setGlobalTlsReferences` attaches `ThreadLocalGlobalWrapperInitAttr` for general-dynamic TLS in C++, with mangled wrapper/init/guard names on Itanium targets.
- Dependencies: `CIRGenCXXABI`, mangle context implementations, CIR attrs (`StaticLocalGuardAttr`, `ThreadLocalGlobalWrapperInitAttr`).
- Integration role: augments globals emitted by `CIRGenDecl.cpp` with the metadata needed by later passes/lowerings to synthesize guard acquisition and TLS wrapper behavior.
- Risks: several important cases are still NYI or narrowly handled, especially non-Itanium TLS mangling and template/global guarded-init edge cases called out in comments.
- Study notes: this file is small but important; it explains why static-local CIR globals carry guard metadata instead of eagerly emitting full guard logic here.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenACC.cpp`
Purpose: OpenACC declaration emission for both statement-scope `declare` and global-scope `declare`/`routine` constructs.

- Important symbols: `OpenACCDeclareCleanup`, `emitOpenACCDeclare`, `emitGlobalOpenACCDecl`, `emitGlobalOpenACCDeclareDataOperands`, `OpenACCGlobalDeclareClauseEmitter`, `emitGlobalOpenACCDeclareDecl`, `emitOpenACCRoutine`, `emitGlobalOpenACCRoutineDecl`, `OpenACCRoutineClauseEmitter`, `emitOpenACCRoutineDecl`.
- Local `declare`: emits `acc.declare_enter` and pushes `OpenACCDeclareCleanup`, which synthesizes matching `acc.declare_exit` plus follow-up `copyout`/`delete` operations based on clause kind.
- Global `declare`: emits dedicated OpenACC global ctor/dtor regions per clause/variable pair, not a single combined function. Helper templates instantiate ops like `CopyinOp`, `CreateOp`, `DeclareDeviceResidentOp`, `DeclareLinkOp`.
- `routine` handling: declaration emission itself is deferred/no-op locally; module-level emission creates `acc.routine` symbols and updates the function’s `routine_info` attribute using clause visitors.
- Dependencies: MLIR OpenACC dialect ops/attrs, AST OpenACC decl/clause classes, helper conversion routines in `CIRGenOpenACCHelpers.h`.
- Integration role: this is the OpenACC-specific path that extends general CIRGen declaration emission with accelerator data-lifetime metadata and routine annotations.
- Risks: logic assumes constrained clause forms and uses `llvm_unreachable` on unexpected defining ops/data clauses; correctness depends on Sema-normalized inputs. Global declare emission duplicates similar ctor/dtor setup code.
- Study notes: the two clause visitors are the best entry points; they encode which OpenACC clauses are currently supported and how they map to MLIR ops.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenMP.cpp`
Purpose: placeholder OpenMP declaration emission hooks.

- Important symbols: `emitOMPThreadPrivateDecl`, `emitOMPGroupPrivateDecl`, `emitOMPCapturedExpr`, `emitOMPAllocateDecl`, `emitOMPDeclareReduction`, `emitOMPDeclareMapper`, `emitOMPRequiresDecl` in both module and function forms.
- Current behavior: every entry point emits `errorNYI(...)`; no CIR OpenMP declaration lowering is implemented here yet.
- Dependencies: OpenMP AST decl classes only.
- Integration role: exists so generic `emitDecl` dispatch can compile and explicitly reject unsupported OpenMP declaration forms.
- Risks: repository users may assume OpenMP parsing works further than it does; all declaration-side lowering is stubbed.
- Study notes: there is no real implementation to trace here; the main value is knowing which OpenMP decl categories CIRGen already recognizes syntactically.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenException.cpp`
Purpose: exception personality selection plus C++ throw/try/catch emission into CIR exception ops and cleanup machinery.

- Important symbols: `EHPersonality` static instances and `get(...)` selectors, `emitCXXThrowExpr`, `emitAnyExprToExn`, `addCatchHandlerAttr`, `emitBeginCatch`, `emitCXXTryStmt`, `isCatchOrCleanupRequired`.
- Personality selection is target/runtime-option driven: MSVC, DWARF, SJLJ, SEH, Wasm, ObjC, ObjC++ all map to specific personality names here.
- Catch setup: `callBeginCatch` creates `cir::BeginCatchOp` and pushes `CallEndCatch`; `initCatchParam` allocates the catch variable and emits either `cir::ConstructCatchParamOp` and/or `cir::InitCatchParamOp` depending on reference/scalar/aggregate/trivial/nontrivial-copy cases.
- Nontrivial catch-copy support: `getOrCreateCopyThunk` synthesizes a `linkonce_odr hidden` helper thunk keyed by canonical catch type mangling, then reuses normal aggregate emission inside that thunk.
- Try lowering: `emitCXXTryStmt` wraps the try block in `cir::TryOp`, builds handler regions with type attrs (`CatchAllAttr`, `UnwindAttr`, RTTI attrs), emits catch bodies, and relies on `RunCleanupsScope` for handler cleanup sequencing.
- Dependencies: `CIRGenCXXABI` for throw/rethrow and catch-handler RTTI, `EHScopeStack`, `CIRGenCleanup` concepts, target/language/codegen options, CIR exception ops.
- Risks: multiple NYI paths remain for ObjC throw objects, sanitizer-sensitive catch construction, async EH, function-try-block implicit rethrow handling, and some GPU/OpenMP cases. Correctness also depends on ABI hooks not shown here.
- Study notes: read personality selection separately from try/catch lowering. The most nontrivial CIR-specific part is catch-parameter construction via `ConstructCatchParamOp` plus optional synthesized copy thunk.
