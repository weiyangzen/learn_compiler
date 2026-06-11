## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/X86.cpp`
Purpose: lowers Clang X86 builtins to LLVM IR in `CodeGenFunction::EmitX86BuiltinExpr`, plus a large set of local helpers for mask conversion, vector shuffles, FMA lowering, CPU feature probes, and ABI-sensitive builtin behavior.

Important symbols/configuration:
- `translateX86ToMsvcIntrin`: maps selected Clang X86 builtin IDs to `CodeGenFunction::MSVCIntrin` before normal arg evaluation to avoid double evaluation.
- `getMaskVecValue`: canonical helper converting integer mask operands into `fixed_vector<i1>`; many AVX-512 mask paths depend on it.
- `emitX86RoundImmediate`: selects constrained vs unconstrained LLVM rounding intrinsics based on `Builder.getIsFPConstrained()` and the immediate’s low 2 bits.
- Memory/mask helpers: `EmitX86MaskedStore`, `EmitX86MaskedLoad`, `EmitX86ExpandLoad`, `EmitX86CompressExpand`, `EmitX86CompressStore`.
- Arithmetic/select helpers: `EmitX86MaskLogic`, `EmitX86FunnelShift`, `EmitX86vpcom`, `EmitX86Select`, `EmitX86ScalarSelect`, `EmitX86MaskedCompare`, `EmitX86ConvertIntToFp`, `EmitX86FMAExpr`, `EmitScalarFMAExpr`, `EmitX86Muldq`, `EmitX86Ternlog`, `EmitX86SExtMask`, `EmitX86CvtF16ToFloatExpr`.
- Runtime CPU queries: `EmitX86CpuIs`, `EmitX86CpuSupports`, `EmitX86CpuInit` read `__cpu_model`, `__cpu_features2`, and call `__cpu_indicator_init`.
- Main dispatcher: `EmitX86BuiltinExpr` evaluates ICE/immediates with `EmitScalarOrConstFoldImmArg`, then lowers hundreds of builtins via switch.

Dependencies:
- Clang CodeGen core via `CGBuiltin.h`, `CodeGenFunction`, `CodeGenModule`.
- LLVM IR builders/intrinsics: `llvm/IR/InlineAsm.h`, `llvm/IR/IntrinsicsX86.h`.
- X86 feature parsing tables via `llvm/TargetParser/X86TargetParser.h` and `.def` expansion.

Integration role:
- This is the X86 builtin-to-IR boundary for Clang CodeGen.
- It bridges frontend builtin IDs from `clang::X86`/`Builtin` to generic LLVM intrinsics, X86-specific intrinsics, inline asm, loads/stores, fences, shuffles, and runtime globals.
- It also handles strict-FP mode, masking semantics, passthrough values, and target runtime conventions.

Risks:
- Heavy dependence on immediate-bit decoding and lane math; off-by-one or lane-width mistakes would silently miscompile vector builtins.
- Several paths deliberately fall back to legacy X86 intrinsics under constrained FP or special mask semantics; behavior differences are subtle.
- CPU feature/runtime layout assumes specific global structs (`__cpu_model`, `__cpu_features2`) matching compiler-rt/libgcc.
- Many builtins use masked select merging rules (`mask`, `maskz`, `mask3`); wrong passthrough choice changes observable semantics.

Study notes:
- Read by helper family, not top-to-bottom: mask helpers, compare/select helpers, FMA/rounding helpers, then the main switch buckets.
- The main design pattern is “upgrade builtin to generic IR if semantics allow; otherwise keep X86 intrinsic”.
- Watch where alignment comes from: some masked ops force `Align(1)`, others derive alignment from the source type.

## `sources/llvm-project/clang/lib/CodeGen/TargetInfo.cpp`
Purpose: provides default implementations for target-codegen hooks declared in `TargetInfo.h`, including unwind sizing, library option formatting, kernel wrapper generation, sync scope IDs, and attribute initialization for branch protection and pointer authentication.

Important symbols/configuration:
- `ABIArgInfo::dump()`: debug printer for ABI classification state; enumerates `ABIArgInfo` kinds and attached coercion/alignment metadata.
- `TargetCodeGenInfo`: owns an `ABIInfo` instance and exposes default target hooks.
- `getSizeOfUnwindException()`: returns 64/48 bytes under SEH depending on pointer size, otherwise 32 bytes.
- `isNoProtoCallVariadic()`: default `false`.
- `getDependentLibraryOption()`: default linker flag is `-l<lib>`.
- `getDeviceKernelCallingConv()` / `setOCLKernelStubCallingConvention()`: default device-kernel behavior for OpenCL is ordinary C calling convention with adjusted function type.
- `getNullPointer()`, `getGlobalVarAddressSpace()`, `getLLVMSyncScopeStr()` and `getLLVMSyncScopeID()`: baseline target defaults.
- `addStackProbeTargetAttributes()`: emits `"stack-probe-size"` / `"no-stack-arg-probe"` function attrs from `CodeGenOptions`.
- `createEnqueuedBlockKernel()`: builds a wrapper kernel function around a block invoke function, preserving default attrs and kernel CC.
- Static attribute helpers: `setBranchProtectionFnAttributes`, `initBranchProtectionFnAttributes`, `setPointerAuthFnAttributes`, `initPointerAuthFnAttributes`.

Dependencies:
- `TargetInfo.h`, `ABIInfo.h`, `ABIInfoImpl.h`, `CodeGenFunction.h`, `CGFunctionInfo.h`.
- LLVM function/type/attribute APIs.

Integration role:
- Central default implementation layer used by all target-specific `TargetCodeGenInfo` subclasses.
- Supplies behavior when a target file does not override a hook.
- Also exposes reusable static helpers for per-function security attributes.

Risks:
- The defaults are intentionally conservative; targets that need custom sync scopes, pointer null semantics, or linker flags must override or they will get generic behavior.
- `createEnqueuedBlockKernel()` is minimal and explicitly notes missing target attribute setup.
- `getSizeOfUnwindException()` is documented as platform-dependent rather than formally derived.

Study notes:
- This file is the baseline contract implementation for `TargetInfo.h`.
- The key distinction is between per-target ABI classification (`ABIInfo`) and broader target-codegen policy (`TargetCodeGenInfo`).

## `sources/llvm-project/clang/lib/CodeGen/TargetInfo.h`
Purpose: declares the `TargetCodeGenInfo` abstraction and factory functions for all supported target-specific codegen implementations.

Important symbols/configuration:
- `class TargetCodeGenInfo`: main virtual hook surface for target-specific codegen behavior.
- Owns `std::unique_ptr<ABIInfo> Info` and optional `std::unique_ptr<SwiftABIInfo> SwiftInfo`.
- Major hook groups:
  - ABI/call behavior: `checkFunctionABI`, `checkFunctionCallABI`, `wouldInliningViolateFunctionCallABI`, `isNoProtoCallVariadic`.
  - EH/return-address: `getSizeOfUnwindException`, `getDwarfEHStackPointer`, `initDwarfEHRegSizeTable`, `decodeReturnAddress`, `encodeReturnAddress`.
  - asm/builtin helpers: `testFPKind`, `adjustInlineAsmType`, `isScalarizableAsmOperand`, `addReturnRegisterOutputs`.
  - target/global/kernel handling: `setTargetAttributes`, `emitTargetMetadata`, `emitTargetGlobals`, `getDeviceKernelCallingConv`, `createEnqueuedBlockKernel`.
  - address space/pointer semantics: `getNullPointer`, `getGlobalVarAddressSpace`, `getSRetAddrSpace`, `getAddrSpaceOfCxaAtexitPtrParam`.
  - atomics/sync scopes: `getLLVMSyncScopeStr`, `getLLVMSyncScopeID`, `setTargetAtomicMetadata`.
  - CUDA/OpenCL/HLSL/WebAssembly hooks.
  - Security attrs helpers for branch protection and pointer auth.
- Nested `TargetOpenCLBlockHelper` interface for target-specific OpenCL block literal fields.
- Factory declarations: `createAArch64TargetCodeGenInfo`, `createAMDGPUTargetCodeGenInfo`, `createX86_64TargetCodeGenInfo`, etc.
- ABI enums: `AArch64ABIKind`, `ARMABIKind`, `PPC64_SVR4_ABIKind`, `WebAssemblyABIKind`, `X86AVXABILevel`.

Dependencies:
- Core CodeGen headers: `CGBuilder.h`, `CGValue.h`, `CodeGenModule.h`.
- AST/target/sync-scope definitions from Clang.
- LLVM forward declarations and small-string utilities.

Integration role:
- This header is the public interface boundary between generic CodeGen and target-specific lowering.
- All target implementation files derive from this API and are instantiated via the factory functions declared here.

Risks:
- Large virtual surface means target subclasses can silently miss required overrides if defaults look plausible.
- Some hooks interact subtly: address spaces, device kernels, ABI checks, and inline-asm typing can affect correctness across multiple CodeGen subsystems.

Study notes:
- Use this file as the map of extension points.
- Pair each virtual with `TargetInfo.cpp` for defaults and with target files under `Targets/` for real overrides.

## `sources/llvm-project/clang/lib/CodeGen/Targets/AArch64.cpp`
Purpose: implements AArch64 ABI classification, variadic argument handling, SME/branch-protection/ptrauth target hooks, and Windows-AArch64-specific linker/stack-probe behavior.

Important symbols/configuration:
- `AArch64ABIInfo : ABIInfo`:
  - Tracks `AArch64ABIKind Kind`.
  - Special-case `WinX86_64CodegenInfo` for Arm64EC varargs classification through x86_64 rules.
  - Core classification methods: `classifyReturnType`, `classifyArgumentType`, `coerceIllegalVector`, `coerceAndExpandPureScalableAggregate`, `passAsAggregateType`, `passAsPureScalableType`, `flattenType`.
  - SVE support: `convertFixedToScalableVectorType`, recognition of `SveFixedLengthData` / `SveFixedLengthPredicate`, PST expansion.
  - Variadic lowering: `EmitDarwinVAArg`, `EmitAAPCSVAArg`, `EmitMSVAArg`, dispatcher `EmitVAArg`.
  - ABI naming: `appendAttributeMangling` for target clones/FMVs.
- `AArch64SwiftABIInfo`: Swift ABI legality for vector types.
- `AArch64TargetCodeGenInfo`:
  - overrides ARC marker, DWARF EH SP reg, return-slot interference, target attrs, asm scalarization, ABI diagnostics, inlining checks.
  - `setTargetAttributes` applies branch-protection attrs and pointer-auth attrs.
- `WindowsAArch64TargetCodeGenInfo`:
  - Windows linker flags: `/DEFAULTLIB:` and `/FAILIFMISMATCH:`.
  - Adds stack-probe attrs for definitions.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, AST decls, diagnostics, `llvm/TargetParser/AArch64TargetParser.h`.
- Relies heavily on `ASTContext`, `TargetInfo`, `CGCXXABI`, LLVM type construction, and Clang target feature parsing.

Integration role:
- This file is the AArch64-specific ABI policy implementation behind the `TargetCodeGenInfo`/`ABIInfo` hooks.
- It decides register vs indirect passing, HFA/HVA handling, scalable vector coercion, varargs layout, and function attribute enforcement.
- It also performs frontend diagnostics for ABI-invalid calls, especially around soft-float and Arm SME streaming/new ZA/ZT0 constraints.

Risks:
- SVE/PST logic is intricate: fixed-length SVE types are represented as scalable IR types for ABI purposes, and the register counters `NSRN`/`NPRN` are easy to misuse.
- Darwin/AAPCS/Win64/Arm64EC all diverge in important ways; cross-ABI regressions are plausible.
- `EmitAAPCSVAArg` manually mirrors va_list layout and register/stack transitions, so structure/layout mismatches would be severe.
- Inlining diagnostics depend on SME attribute interpretation; mistakes can produce invalid always-inline behavior.

Study notes:
- The highest-signal paths are `classifyArgumentType`, `classifyReturnType`, and `EmitAAPCSVAArg`.
- Follow the register accounting variables: `NSRN` for FP/SIMD/SVE data vectors, `NPRN` for predicate registers.
- The target-codegen class here is not just attribute plumbing; it also enforces ABI correctness with diagnostics.

## `sources/llvm-project/clang/lib/CodeGen/Targets/AMDGPU.cpp`
Purpose: implements AMDGPU ABI lowering for normal functions and kernels, AMDGPU-specific function/global attributes, address-space semantics, sync scopes, atomic metadata, and OpenCL device-enqueue kernel wrapping.

Important symbols/configuration:
- `AMDGPUABIInfo : DefaultABIInfo`:
  - `MaxNumRegsForArgsRet = 16`.
  - `numRegsForType`: estimates VGPR/register pressure for scalars, vectors, records.
  - HFA-like policy is permissive: `isHomogeneousAggregateBaseType` returns true; size constraint enforced by register count.
  - `classifyReturnType`, `classifyKernelArgumentType`, `classifyArgumentType`, `computeInfo`, `EmitVAArg`.
  - Kernel args are always direct from a special buffer; aggregates often become `IndirectAliased` in constant AS.
  - HIP kernel pointer coercion: `coerceKernelArgumentType` converts generic pointers to device/global AS.
- `containsOnlyPackableIntegerTypes`: helper deciding whether small aggregates should be packed into integer registers rather than preserved structurally.
- `AMDGPUTargetCodeGenInfo`:
  - disables libcalls with `supportsLibCall() = false`.
  - `setFunctionDeclAttributes` handles `ReqdWorkGroupSize`, flat workgroup size, waves/EU, SGPR/VGPR counts, max workgroups, cluster dims.
  - `setTargetAttributes` handles protected visibility promotion and AMDGPU codegen attrs (`amdgpu-ieee`, waitcnt profiling).
  - overrides kernel CC, null pointers, sret AS, global var AS, sync scope strings, atomic metadata, enqueued-block kernel creation, static extern C alias policy, DWARF bitfield separators, CUDA kernel CC.
- Helper functions on `CodeGenModule`: `handleAMDGPUFlatWorkGroupSizeAttr`, `handleAMDGPUWavesPerEUAttr`.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, C++ AST decls, LLVM string helpers, `llvm/Support/AMDGPUAddrSpace.h`.
- Uses Clang language modes for OpenCL/HIP/CUDA and target AS mappings.

Integration role:
- Defines how AMDGPU device code crosses the ABI boundary: register budgeting, packing, byref/byval decisions, kernel parameter address spaces, metadata, and runtime handle generation.
- Bridges frontend attributes into LLVM AMDGPU function attributes and metadata expected by the backend/runtime.

Risks:
- Register estimation is approximate and policy-driven; wrong `numRegsForType` behavior changes by-value vs by-reference ABI choices.
- Address-space correctness is central: null pointer emission, kernel pointer coercion, sret AS, and global AS selection all affect backend legality.
- `containsOnlyPackableIntegerTypes` recursively changes ABI shape for small structs; subtle field-type changes can change calling convention.
- `createEnqueuedBlockKernel` emits runtime-handle metadata/sections and OpenCL arg metadata; runtime/backend coupling is tight.

Study notes:
- Separate “normal function ABI” from “kernel ABI”; they follow different rules.
- The most important target hooks here are address-space related, not just arg classification.
- For atomics, note the metadata-based communication to later AMDGPU optimization/lowering passes.

## `sources/llvm-project/clang/lib/CodeGen/Targets/ARC.cpp`
Purpose: implements ABI classification for the ARC target, using an 8-register argument passing model with explicit register-state tracking.

Important symbols/configuration:
- `ARCABIInfo : DefaultABIInfo` with nested `CCState { unsigned FreeRegs; }`.
- `computeInfo`: initializes `FreeRegs = 8`, classifies return and args, then decrements register budget via `updateState`.
- Indirect helpers:
  - `getIndirectByRef`: indirect, optionally `inreg` if a free register exists.
  - `getIndirectByValue`: byval indirect with minimum ABI stack alignment 4 bytes.
- `classifyArgumentType`:
  - honors C++ record ABI decisions first.
  - aggregates with flexible arrays are indirect-by-value.
  - empty records ignored.
  - aggregates otherwise coerced to a struct of `i32` chunks, direct-in-reg if enough registers remain.
  - wide `_BitInt` over 64 bits becomes indirect.
  - promotable integers become `Extend` or `ExtendInReg`; others `Direct` or `DirectInReg`.
- `classifyReturnType`:
  - complex types returned `DirectInReg`.
  - returns larger than 4 registers are indirect-by-ref.
  - otherwise falls back to `DefaultABIInfo`.
- `EmitVAArg`: simple `emitVoidPtrVAArg` with 4-byte slot size.
- `ARCTargetCodeGenInfo`: thin wrapper constructing `ARCABIInfo`.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, generic DefaultABIInfo behavior.

Integration role:
- Supplies ARC-specific calling convention classification through the shared `TargetCodeGenInfo`/`ABIInfo` interface.
- The register-budget bookkeeping is the distinguishing behavior versus the default ABI paths.

Risks:
- `updateState` must stay consistent with the actual ABIArgInfo produced; mismatches would desynchronize register allocation assumptions for later args.
- Aggregate coercion to `struct{i32,...}` changes IR shape deliberately; this is ABI-sensitive.
- Flexible-array and large `_BitInt` cases force indirect passing and are easy edge cases to miss in refactors.

Study notes:
- This is a compact example of a target ABI file where the core idea is register-budget accounting rather than complex target attributes.
- Read `computeInfo`, `updateState`, and `classifyArgumentType` together; they form one policy loop.
