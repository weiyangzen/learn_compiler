## `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`

This chunk is the tail of Clang builtin lowering in `CodeGenFunction`, plus helper lowering for alignment builtins. It translates selected Clang builtin calls into LLVM IR, runtime calls, target intrinsics, or fallback library calls.

**Purpose and Integration Role**

The visible code sits inside builtin dispatch, handling special builtins before falling through to generic library, target intrinsic, target-specific, HLSL, HIP StdPar, or unsupported-builtin paths. It is part of Clang CodeGen’s bridge from AST `CallExpr` builtin invocations to LLVM IR.

Major visible responsibilities:

- Lower OpenCL `enqueue_kernel` overload shapes into runtime calls.
- Lower OpenCL kernel query builtins using enqueued block metadata.
- Lower half load/store builtins.
- Route device `printf` for NVPTX, AMDGCN, and AMD SPIR-V HIP targets.
- Emit LLVM intrinsics for canonicalize, thread pointer, XRay events, target builtins, AMX casts, and pointer masking.
- Lower Microsoft `va_list` builtins.
- Resolve CUDA device-side mangled names.
- Provide generic fallback behavior for builtin aliases, predefined libc functions, target builtins, HLSL builtins, and unsupported builtins.
- Implement `EmitBuiltinIsAligned` and `EmitBuiltinAlignTo`.

**Important Symbols and Configuration**

Key visible symbols:

- `CodeGenFunction::EmitBuiltinIsAligned`
- `CodeGenFunction::EmitBuiltinAlignTo`
- `BuiltinAlignArgs`
- `CreateArrayForSizeVar`
- `EmitRuntimeCall`
- `CGM.CreateRuntimeFunction`
- `CGM.getOpenCLRuntime().emitOpenCLEnqueuedBlock`
- `EmitTargetBuiltinExpr`
- `EmitHLSLBuiltinExpr`
- `EmitHipStdParUnsupportedBuiltin`
- `shouldEmitBuiltinAsIR`
- `emitLibraryCall`
- `checkTargetFeatures`

Important builtin cases include:

- OpenCL enqueue/query:
  - `BIget_kernel_work_group_size`
  - `BIget_kernel_preferred_work_group_size_multiple`
  - `BIget_kernel_max_sub_group_size_for_ndrange`
  - `BIget_kernel_sub_group_count_for_ndrange`
- Half builtins:
  - `BI__builtin_store_half`
  - `BI__builtin_store_halff`
  - `BI__builtin_load_half`
  - `BI__builtin_load_halff`
- Printf:
  - `BI__builtin_printf`
  - `BIprintf`
- Floating-point:
  - `BI__builtin_canonicalize*`
- Runtime/platform:
  - `BI__builtin_thread_pointer`
  - `BI__builtin_os_log_format`
  - `BI__xray_customevent`
  - `BI__xray_typedevent`
- Microsoft varargs:
  - `BI__builtin_ms_va_start`
  - `BI__builtin_ms_va_end`
  - `BI__builtin_ms_va_copy`
- CUDA:
  - `BI__builtin_get_device_side_mangled_name`

Configuration gates visible in the chunk:

- Target triple checks for `NVPTX`, `AMDGCN`, `SPIRV`, AMD vendor, and AMDHSA OS.
- `getLangOpts().HIP`
- `getLangOpts().HLSL`
- `getLangOpts().HIPStdPar`
- `getLangOpts().CUDAIsDevice`
- `getLangOpts().PointerOverflowDefined`
- `getCodeGenOpts().XRayInstrumentationBundle`
- `XRayInstrumentAttr`
- target TLS support via `TargetInfo::isTLSSupported`.

OpenCL runtime function names emitted here include:

- `__enqueue_kernel_varargs`
- `__enqueue_kernel_basic_events`
- `__enqueue_kernel_events_varargs`
- `__get_kernel_work_group_size_impl`
- `__get_kernel_preferred_work_group_size_multiple_impl`
- `__get_kernel_max_sub_group_size_for_ndrange_impl`
- `__get_kernel_sub_group_count_for_ndrange_impl`

**Dependencies**

This code depends heavily on Clang CodeGen infrastructure:

- AST entities: `CallExpr`, `Expr`, `QualType`, `DeclRefExpr`.
- CodeGen abstractions: `RValue`, `LValue`, `Address`, `ReturnValueSlot`, `CodeGenModule`, `CodeGenFunction`.
- LLVM IR building: `llvm::Value`, `llvm::Type`, `llvm::FunctionType`, `llvm::Function`, `llvm::Intrinsic`, `llvm::PointerType`, `llvm::IntegerType`, `llvm::ConstantInt`.
- Target/runtime services:
  - OpenCL runtime lowering.
  - CUDA runtime name lookup.
  - target triple and address-space mapping.
  - builtin metadata from `BuiltinInfo`.
  - LLVM data layout for pointer index width and preferred alignment.

**Risks and Edge Cases**

- OpenCL enqueue lowering relies on signature shape already being semantically validated. The code has asserts and an `llvm_unreachable`, but little defensive recovery.
- `CreateArrayForSizeVar` assumes at least one variadic size argument when used; otherwise `ElemPtr` would not be initialized. Visible call sites appear to use it only for vararg forms.
- Event pointer arguments handle null pointer constants specially because Sema allows literal `0`; non-null cases are cast into OpenCL generic address space.
- Runtime ABI compatibility is sensitive: argument order, integer widths, generic address-space pointer casts, and runtime function names must match the OpenCL runtime ABI.
- XRay event builtins silently produce ignored `RValue`s when instrumentation is disabled, the relevant bundle is absent, or attributes suppress emission.
- The target intrinsic path performs bitcasts/address-space casts to match LLVM intrinsic signatures. This is powerful but risky if builtin metadata and intrinsic signatures drift.
- AMX builtins need special vector/tile casts using `x86_cast_vector_to_tile` and `x86_cast_tile_to_vector`.
- `EmitBuiltinAlignTo` uses `ptrmask` for pointer alignment and integer `and` for integer alignment. It computes `alignment - 1` as a mask, so correctness depends on alignment values satisfying the builtin contract, likely power-of-two alignment.
- Pointer align-up behavior differs based on `PointerOverflowDefined`: either plain GEP or checked in-bounds GEP emission.

**Study Notes**

This chunk is a useful map of Clang’s builtin lowering strategy:

- First, explicitly handle builtins needing special ABI/runtime behavior.
- Then, lower builtin aliases and predefined libc functions through normal call machinery.
- Then, check target features and try LLVM target intrinsic mapping.
- Then, delegate to target-specific or language-specific builtin emitters.
- Finally, report unsupported builtin use and return undef.

The alignment helper is self-contained: `BuiltinAlignArgs` normalizes source, alignment, integer width, and mask; `EmitBuiltinIsAligned` tests low bits; `EmitBuiltinAlignTo` clears low bits after optional align-up adjustment.
