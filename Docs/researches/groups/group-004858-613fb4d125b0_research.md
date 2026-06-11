## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinX86.cpp`
Purpose: x86/x86_64 builtin lowering for CIR. The file is a large dispatcher from Clang builtin IDs to either native CIR ops (`VecShuffleOp`, `SqrtOp`, `AtomicFenceOp`, `CpuIdOp`, etc.) or named intrinsic calls that later lower further.

Important symbols/configuration:
- `CIRGenFunction::emitX86BuiltinExpr` is the entry point; it evaluates builtin operands, tracks ICE requirements from `ASTContext::GetBuiltinType`, and switches on `builtinID`.
- Helper families:
  - mask/vector helpers: `getMaskVecValue`, `emitX86Select`, `emitX86ScalarSelect`, `emitX86MaskLogic`, `emitX86MaskAddLogic`, `emitX86MaskTest`, `emitX86MaskedCompare`, `emitX86MaskedCompareResult`
  - shuffle/permutation helpers: `emitPshufWord`, `computeFullLaneShuffleMask`, `emitVecInsert`
  - intrinsic wrappers: `emitPrefetch`, `emitX86CompressStore`, `emitX86CompressExpand`, `emitX86FunnelShift`, `emitX86Muldq`, `emitX86CvtF16ToFloatExpr`, `emitX86Fpclass`, `emitX86Aes`, `emitX86Aeswide`, `emitEncodeKey`
  - FP compare adaptation: `emitVectorFCmp` works around CIR lacking unordered x86 predicates by optionally inverting ordered comparisons.
- Heavy use of `cir::MissingFeatures::*` assertions and explicit `cgm.errorNYI(...)` gates visible throughout.

Dependencies:
- Core CIR codegen types: `CIRGenBuilder`, `CIRGenFunction`, `CIRGenModule`
- Clang builtin tables: `clang/Basic/Builtins.h`, `TargetBuiltins.h`
- CIR dialect ops/types/attrs: vector, cast, compare, record, pointer, atomic fence, prefetch
- Data-layout-sensitive logic via `cgm.getDataLayout()`

Integration role:
- Sits between semantic builtin IDs and CIR/MLIR emission.
- Encodes ABI- and ISA-specific details such as mask width handling, lane-local shuffle semantics, split 64-bit xsave masks, CUDA-like structured intrinsic returns, and memory alignment for masked loads/stores.
- Several builtins are lowered to structured return records and explicit stores, so later passes must preserve the intended result layout.

Risks:
- Coverage is incomplete; many builtins still error as NYI, including CPU feature queries, many masked stores, several compares, pternlog, carry/borrow ops, and others.
- Some helpers rely on constant operands without much fallback, e.g. `emitVecInsert`, many immediate-driven shuffles, SAE/rounding checks.
- Comments note semantic gaps: unordered FP compares are emulated via inversion; `undef` builtins are lowered as zero; aggregate mask reshaping for `<8` lanes depends on shuffle patterns.
- Potential bug surface in argument ordering/typing for helpers that reconstruct records or masks; e.g. `emitX86CompressExpand` computes `maskValue` from `inputVector`, which is non-obvious and worth tracing carefully.

Study notes:
- Read this by helper cluster, not by the full switch.
- The main pattern is: normalize operands into CIR-friendly vector/mask form, emit a CIR op or named intrinsic, then bitcast/select/store back into x86 builtin ABI shape.
- Good anchors for understanding style: masked compare flow, funnel shift lowering, AES/encodekey structured returns, and masked load/store handling.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDANV.cpp`
Purpose: NVIDIA CUDA/HIP-specific `CIRGenCUDARuntime` implementation for emitting kernel stubs and host-side kernel launch glue.

Important symbols/configuration:
- `CIRGenNVCUDARuntime` derives from `CIRGenCUDARuntime`.
- State:
  - `prefix` selects `"cuda"` vs `"hip"`
  - `kernelHandles` maps a device stub name to the symbol used as the host-visible kernel handle
  - `kernelStubs` maps that handle back to the stub op
  - `deviceMC` stores a CUDA device-side `MangleContext`
- Key methods:
  - `prepareKernelArgs` builds `void *args[]` by allocating an array and storing addresses of local kernel parameters
  - `emitDeviceStubBodyNew` emits the CUDA 9+/HIP “new launch API” path using `[cuda|hip]LaunchKernel` plus `__cudaPopCallConfiguration`/`__hipPopCallConfiguration`
  - `emitDeviceStub` patches HIP globals, then selects new-launch vs legacy path
  - `getKernelHandle` chooses function handle reuse for CUDA or creates/stabilizes a global handle for HIP

Dependencies:
- `CIRGenCUDARuntime`, `CIRGenFunction`, `CIRGenModule`
- AST runtime lookups through `TranslationUnitDecl`, `DeclContext::lookup`, `FunctionDecl`
- CUDA/HIP language options: `OffloadViaLLVM`, `HIP`, `GPUDefaultStream`, `HIPUseNewLaunchAPI`
- CIR ops for allocas, ptr stride, casts, global references, runtime calls

Integration role:
- Bridges host-generated CIR and CUDA/HIP runtime entrypoints.
- Materializes launch configuration state from runtime helpers, packages kernel arguments, resolves the kernel symbol/handle, and emits the actual runtime call.
- Supports the divergence between CUDA and HIP symbol models: CUDA can use the stub/function directly, HIP may require a dedicated global handle.

Risks:
- Legacy launch path is entirely NYI.
- `OffloadViaLLVM` is explicitly rejected in constructor and again in stub emission.
- Runtime function discovery depends on AST declarations already being present in the TU; missing `cudaLaunchKernel`/`hipLaunchKernel` declarations are a hard error.
- MSVC CUDA stub handling is NYI.
- Handle bookkeeping is subtle: reused names with changed functions trigger different update behavior for HIP vs non-HIP.

Study notes:
- The most important control point is `emitDeviceStubBodyNew`; it shows the whole launch protocol.
- Trace `kernelHandles`/`kernelStubs` together to understand host/device symbol identity rules.
- The `GPUDefaultStream` suffix logic (`_spt`, `_ptsz`) is one of the few visible runtime-configuration decisions in this subset.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.cpp`
Purpose: base CUDA kernel call emission shared by runtime implementations.

Important symbols/configuration:
- `CIRGenCUDARuntime::emitCUDAKernelCallExpr` is the only implementation here.
- It emits `expr->getConfig()` as a boolean guard via `emitIfOnBoolExpr`; if true, it emits the actual callee and call, otherwise it yields without calling.

Dependencies:
- `CIRGenCUDARuntime.h`
- `CIRGenFunction`
- `clang::CUDAKernelCallExpr`
- CIR yield op

Integration role:
- Provides the generic AST-to-CIR behavior for a CUDA kernel call expression, leaving runtime-specific stub generation to subclasses.
- Encodes launch gating through the config expression instead of calling unconditionally.

Risks:
- Very thin abstraction; almost all runtime behavior lives elsewhere.
- Returns `RValue::get(nullptr)`, so callers must treat kernel launches as non-value-producing statements.
- Behavior depends on `emitIfOnBoolExpr` semantics, which are not shown here.

Study notes:
- This file is best read as the AST hook, not the runtime implementation.
- The interesting missing link is how `expr->getConfig()` is lowered and how that interacts with stub generation in the NV runtime file.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.h`
Purpose: abstract interface for CUDA runtime-specific code generation in CIR.

Important symbols/configuration:
- `CIRGenCUDARuntime` stores `CIRGenModule &cgm`.
- Pure virtual interface:
  - `emitDeviceStub`
  - `getKernelHandle`
  - `getKernelStub`
- Shared virtual behavior:
  - `emitCUDAKernelCallExpr`
- Factory:
  - `createNVCUDARuntime(CIRGenModule &cgm)`

Dependencies:
- CIR dialect header for `cir::FuncOp`
- Forward declarations for kernel call AST and CIRGen types

Integration role:
- Defines the boundary between generic CIR codegen and vendor/runtime-specific CUDA launch handling.
- Keeps kernel-handle management abstract, which matches the CUDA vs HIP differences visible in the NV implementation.

Risks:
- Interface is intentionally narrow; any runtime feature outside stubs/handles/call-expr lowering will require widening it.
- Uses raw `mlir::Operation *` for handles/stubs, which is flexible but weakly typed.

Study notes:
- Read this before `CIRGenCUDANV.cpp`; it explains which responsibilities are runtime-polymorphic.
- The handle/stub split is important because the concrete implementation uses different symbol identities for CUDA and HIP.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXX.cpp`
Purpose: C++-specific CIR generation for constructors/destructors, static/global variable initialization, destruction, and invariant metadata.

Important symbols/configuration:
- `emitDeclInvariant` and `CIRGenFunction::emitInvariantStart` emit `llvm.invariant.start`-style intrinsic calls when optimizing.
- `emitDeclInit` emits initialization code into a global’s ctor region based on evaluation kind: scalar, complex, or aggregate.
- `emitDeclDestroy` emits teardown into a dtor region, either as a direct destructor call or via generic destroy logic.
- `CIRGenModule::codegenCXXStructor` drives CIR generation for a constructor/destructor function definition.
- `emitCXXSpecialVarDeclInit`, `emitCXXGlobalVarDeclInit`, and `emitCXXStaticLocalVarDeclInit` attach initialization/destruction logic to CIR regions instead of eagerly building helper functions.

Dependencies:
- `CIRGenCXXABI`, `CIRGenFunction`, `CIRGenModule`
- AST `GlobalDecl`, `VarDecl`, `CXXRecordDecl`
- CIR dialect attrs/ops like `LocalInitOp`, ctor/dtor/yield regions
- Many `cir::MissingFeatures` checks around address spaces, OpenMP/OpenCL, ObjC GC, etc.

Integration role:
- Encodes CIR’s design choice to attach ctor/dtor regions directly to globals/static locals, deferring helper-function materialization to later lowering.
- Bridges AST initialization/destruction semantics with CIR region-based representation.
- Consults ABI hooks for destructor registration and structor address/type resolution.

Risks:
- Many paths assume unavailable features are absent: address-space casts for constructors, OpenMP/OpenCL cases, GC, and some destructor registration scenarios.
- Destructor emission has a typed-pointer repair path for narrowed union/global initializer types; this is correctness-critical and easy to regress.
- Region insertion-point management is intricate, especially for reference initialization and invariant insertion before `yield`.

Study notes:
- The main conceptual shift from classic LLVM codegen is region attachment on globals instead of separate synthesized init/dtor functions.
- Focus on `emitCXXSpecialVarDeclInit`: it centralizes most policy decisions for globals vs static locals, constant storage, invariant emission, and destruction.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.cpp`
Purpose: shared base implementation for ABI-dependent C++ codegen behaviors, supplying common defaults and helpers.

Important symbols/configuration:
- `addImplicitConstructorArgs` inserts ABI-provided prefix/suffix constructor args into a `CallArgList`.
- `buildThisParam` synthesizes the implicit `this` parameter decl and records it in `CIRGenFunction`.
- `loadIncomingCXXThis` and `setCXXABIThisValue` manage the `this` pointer flow in CIRGen.
- `getArrayCookieSize` / `requiresArrayCookie` provide common array-new cookie policy.
- `emitReturnFromThunk` emits a scalar/complex thunk return through normal RValue handling.
- `getCXXDestructorLinkage` defaults to module linkage rules.

Dependencies:
- `CIRGenCXXABI.h`, `CIRGenFunction`
- AST C++ declarations and expressions: constructors, new-expr, method decls, destructors

Integration role:
- Supplies reusable ABI-neutral logic used by concrete ABI implementations.
- Stores/owns the `MangleContext`, tying ABI codegen to name mangling.
- Establishes conventions for hidden `this`, structor implicit args, cookies, catch-all type info, and thunk returns.

Risks:
- Several behaviors are deliberately minimal defaults; concrete ABIs must override many operations correctly.
- `requiresArrayCookie` only reflects the visible policy here; concrete ABI cookie layout is elsewhere.
- `buildThisParam` relies on synthetic decl creation and `CIRGenFunction` side state, so downstream code must keep those invariants intact.

Study notes:
- Read this alongside the header: the cpp gives the “default ABI” pieces, while the header shows the full required surface area for a real ABI.
- The constructor-arg insertion helper is especially useful for understanding how ABI extras are spliced around user arguments.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.h`
Purpose: abstract contract for C++ ABI-specific CIR code generation.

Important symbols/configuration:
- Central class: `CIRGenCXXABI`
- Major responsibility groups:
  - structor emission/signature shaping: `emitCXXStructor`, `buildStructorSignature`, `getImplicitConstructorArgs`, `addImplicitStructorParams`
  - virtual dispatch/vtables/thunks: `buildVirtualMethodAttr`, `getVirtualFunctionPointer`, `emitVTableDefinitions`, `emitVirtualInheritanceTables`, `performThisAdjustment`, `performReturnAdjustment`, `setThunkLinkage`
  - RTTI/exceptions/casts: `emitDynamicCast`, `emitTypeid`, `emitThrow`, `emitRethrow`, `getAddrOfRTTIDescriptor`
  - destruction/deletion: `emitDestructorCall`, `emitVirtualDestructorCall`, `registerGlobalDtor`, `emitVirtualObjectDelete`
  - array cookies and zero-initialization policy
- Helper structs:
  - `AddedStructorArgCounts`
  - `AddedStructorArgs` with prefix/suffix `Arg` entries
- Stores `CIRGenModule &cgm` and `std::unique_ptr<MangleContext> mangleContext`.

Dependencies:
- Broadly coupled to `CIRGenCall`, `CIRGenCleanup`, `CIRGenFunction`, `CIRGenModule`
- AST mangling, C++ declarations, delete/new expressions, vtable-related types

Integration role:
- This is the ABI seam for most nontrivial C++ lowering decisions in CIR.
- `CIRGenModule`, `CIRGenFunction`, and call arrangement code consult it for hidden params, `this` typing, constructor/destructor variants, vtables, RTTI, thunks, and global destructor registration.

Risks:
- Very large abstract surface; incomplete implementations will fail in many unrelated parts of C++ codegen.
- Several defaults are intentionally permissive (`canCallMismatchedFunctionType`, `adjustThisArgumentForVirtualFunctionCall`) and can be wrong for stricter targets unless overridden.
- State accessors (`getThisDecl`, structor implicit param/value setters) expose `CIRGenFunction` internals, so ABI and core codegen are tightly coupled.

Study notes:
- This header is a map of CIR’s C++ ABI problem space.
- The most useful reading strategy is to group methods by feature area rather than by declaration order.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.cpp`
Purpose: call lowering, function signature arrangement, and attribute construction for CIR function definitions and call sites.

Important symbols/configuration:
- `CIRGenFunctionInfo::create` and `CIRGenTypes::getFunctionType` build call signatures from canonical Clang types.
- Call arrangement helpers:
  - `arrangeCXXStructorDeclaration`
  - `arrangeCXXConstructorCall`
  - `arrangeCXXMethodDeclaration`
  - `arrangeCXXMethodType`
  - `arrangeFunctionDeclaration`
  - `arrangeFreeFunctionCall` / `arrangeFreeFunctionType`
- Attribute machinery:
  - `constructAttributeList`
  - `constructFunctionReturnAttributes`
  - `constructFunctionArgumentAttributes`
  - helpers for no-builtin, default attrs, `ZeroCallUsedRegs`, `noundef`, `nofpclass`
- Emission flow:
  - `emitCallArgs` / `emitCallArg`
  - `emitDelegateCallArg`
  - `emitCall`
  - `emitRuntimeCall`
- Supporting logic:
  - `CIRGenCallee::prepareConcreteCallee`
  - `CallArg::getRValue` / `copyInto`
  - `emitAggregateStore`, `emitAnyExprToTemp`, `getVarArgType`

Dependencies:
- Core call/ABI modules: `CIRGenCall.h`, `CIRGenCXXABI.h`, `CIRGenFunction.h`, `CIRGenFunctionInfo.h`
- Clang AST function/method/prototype metadata
- LLVM dialect attrs used on CIR calls (`nonnull`, `align`, `noundef`, `nofpclass`, etc.)
- Many `cir::MissingFeatures` assertions showing incomplete ABI lowering, padding, exceptions, MS ABI, sanitizers, inalloca, musttail, aggregate coercions, and more

Integration role:
- This is the core adapter from Clang semantic call information to CIR call ops and CIR function types.
- It also centralizes function/call-site attribute derivation from language options, target decl attrs, ABI info, and special CUDA kernel naming.
- Handles one notable verifier-compatibility case: if a direct callee symbol’s stored CIR function type differs from the call-site expectation, it demotes to an indirect call through a bitcasted function pointer.

Risks:
- Many ABI/coercion paths are still NYI, especially aggregate coercions, padding, widening integer args, some cleanup/invoke scenarios, and MS-specific evaluation order details.
- Attribute logic is broad and subtle; incorrect mapping of `restrict`, `nonnull`, `noundef`, `dereferenceable`, or floating-point class constraints can silently change optimization/legalization behavior.
- Call emission assumes limited result shapes and mostly direct argument-type agreement; mismatches outside the direct/indirect-call workaround will fail or error.
- Explicit-object member function handling is special-cased in `arrangeCXXMethodDeclaration`; this is a fragile area if more C++23 method forms arrive.

Study notes:
- The file has two major themes: “signature arrangement” and “actual call emission”; read them separately.
- The direct-to-indirect fallback for mismatched function signatures is an important local workaround for asm-renamed/mismatched declarations.
- Attribute construction is as important as the call op itself because later optimization/lowering correctness depends on it.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.h`
Purpose: declarations for CIR call abstraction types: callees, argument lists, and return slots.

Important symbols/configuration:
- `CIRGenCalleeInfo`: lightweight wrapper for a `FunctionProtoType` and/or `GlobalDecl`.
- `CIRGenCallee`: tagged union representing ordinary direct/indirect callees plus special cases:
  - builtin
  - pseudo-destructor
  - virtual call (stores `CallExpr`, method `GlobalDecl`, `this` address, and function type)
- `FunctionArgList`: vector of `VarDecl*` for formal parameters.
- `CallArg`: value-or-lvalue call argument wrapper with `getRValue`, `getKnownLValue`, `getKnownRValue`, `copyInto`, and single-use tracking via `isUsed`.
- `CallArgList`: vector wrapper with helpers `add`, `addUncopiedAggregate`, `addFrom`.
- `ReturnValueSlot`: wrapper around an optional destination `Address`.

Dependencies:
- `CIRGenValue.h`
- AST `GlobalDecl`
- MLIR operation pointers
- LLVM small vectors

Integration role:
- Provides the core data structures consumed by `CIRGenCall.cpp` and other emitters when building calls or signatures.
- Encodes delayed callee resolution for virtual dispatch and supports aggregate-by-lvalue argument passing without copying until needed.

Risks:
- `CIRGenCallee` uses a raw-pointer/tagged-union scheme with `uintptr_t` reinterpretation; correctness depends on strict invariants between `SpecialKind` tags and stored payloads.
- `CallArg` is intentionally single-use in some accessors; misuse can trip assertions or duplicate emission.
- `mlir::Operation *` is used instead of stronger typed handles for ordinary callees.

Study notes:
- This header is the vocabulary for the call-emission file.
- The most important design choice is that `CallArg` can carry either an `RValue` or an `LValue`, which delays copying aggregates until the emitter knows what form the call needs.
