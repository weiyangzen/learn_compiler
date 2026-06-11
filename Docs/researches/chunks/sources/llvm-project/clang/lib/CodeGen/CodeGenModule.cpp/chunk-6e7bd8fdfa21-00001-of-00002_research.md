## `sources/llvm-project/clang/lib/CodeGen/CodeGenModule.cpp`

This chunk is the front and middle of Clang’s `CodeGenModule` implementation: the per-translation-unit coordinator that lowers Clang AST declarations into LLVM IR module state. It owns target ABI selection, runtime setup, global/function emission, deferred emission, module metadata, sanitizer/profile/debug hooks, OpenCL/OpenMP/CUDA/HIP/HLSL integration, symbol mangling, linkage, visibility, TLS, COMDAT, and constructor/destructor list emission.

Important symbols and flows:

- `createCXXABI()` selects Itanium vs Microsoft C++ ABI from `TargetCXXABI`.
- `createTargetCodeGenInfo()` is a large target switch over `llvm::Triple`, choosing ABI/codegen helpers for x86, AArch64, ARM, PPC, RISC-V, BPF, GPU, SPIR-V, DirectX, etc.
- `CodeGenModule::CodeGenModule(...)` initializes cached LLVM types, ABI/type mappers, runtimes, TBAA, debug info, profile readers, coverage, module-name hashing, hotpatch lists, and data-layout consistency checks.
- `Release()` is the major finalization pipeline: emits deferred work, global init/cleanup/TLS functions, OpenMP/CUDA/HIP metadata, ctor/dtor lists, annotations, aliases, coverage, PGO, sanitizer metadata, platform module flags, backend options, embedded offload objects, DLL visibility normalization, musttail diagnostics, and errno TBAA metadata.
- `EmitGlobal()`, `EmitDeferred()`, `EmitGlobalDefinition()`, `EmitGlobalVarDefinition()`, `GetOrCreateLLVMFunction()`, and `GetOrCreateLLVMGlobal()` form the core declaration-to-IR emission machinery.
- `getMangledNameImpl()`, `getMangledName()`, `UpdateMultiVersionNames()`, and multiversion resolver helpers manage ABI mangling, CUDA/HIP kernel names, unique internal linkage suffixes, CPU dispatch, `target`, `target_version`, and `target_clones`.
- `setGlobalVisibility()`, `shouldAssumeDSOLocal()`, `setDSOLocal()`, `setDLLImportDLLExport()`, and `setGVProperties*()` encode platform-specific symbol visibility/storage rules.
- `checkAliases()` validates LLVM aliases/ifuncs after emission, catches cyclic/undefined aliases, function-variable alias mismatches, weak alias compatibility, section mismatches, AIX `toc-data` limitations, and disables sanitizer instrumentation for ifunc resolvers.
- `SetLLVMFunctionAttributes*()` and `SetFunctionAttributes()` translate Clang attributes/options into LLVM function attributes: calling convention, stack protector, unwind tables, `optnone`, inlining, `naked`, hot/cold/minsize, target CPU/features, CFI/KCFI metadata, OpenMP SIMD metadata, callback metadata, SYCL module ids, etc.
- `EmitOpenCLMetadata()` and `GenKernelArgMetadata()` generate OpenCL/SPIR version and kernel argument metadata.
- `emitLLVMUsed()`, `addUsedGlobal()`, and related helpers create `llvm.used` / `llvm.compiler.used`.
- `EmitModuleLinkOptions()` walks Clang modules and emits `llvm.linker.options` / ELF dependent library metadata.
- The visible chunk ends inside `EmitGlobalVarDefinition()` after setting linkage and DLL storage class, so later variable-finalization behavior is not visible here.

Key dependencies visible in this chunk:

- Clang AST/codegen internals: `ASTContext`, `Decl*`, `MangleContext`, `CodeGenTypes`, `CodeGenFunction`, `CGDebugInfo`, `CGOpenMPRuntime`, `CGCXXABI`, `TargetCodeGenInfo`.
- LLVM IR APIs: `llvm::Module`, `llvm::Function`, `llvm::GlobalVariable`, `llvm::GlobalAlias`, `llvm::GlobalIFunc`, metadata, attributes, `DataLayout`, `Triple`, module flags.
- Profile/debug/sanitizer infrastructure: PGO readers, coverage mapping, TBAA, KCFI/CFI, XRay/profile/no-sanitize lists.
- Target parsers and binary ABI metadata: ARM build attributes, AArch64 parser, RISC-V ISA info, X86 target parser, ELF constants.

Integration role:

This file is a central integration layer between Clang semantic analysis and LLVM IR. It does not merely emit individual functions; it also preserves ABI contracts across targets, language modes, and toolchain features. Backend-relevant output includes module flags, target attributes, symbol visibility, COMDATs, address spaces, ctor/dtor arrays, sanitizer metadata, OpenCL/HIP/CUDA/OpenMP offload metadata, and platform-specific ABI metadata for ARM, AArch64, RISC-V, z/OS, Windows, ELF, COFF, Mach-O, and WebAssembly.

Risks and fragile areas:

- Target ABI selection is highly conditional; adding a target or ABI requires updates in several places, not just `createTargetCodeGenInfo()`.
- Deferred emission is recursive and stateful; changes can affect symbol order, linkage, or whether inline/template/module-owned definitions are emitted.
- Multiversion function handling has many target-specific exceptions, especially AArch64, AIX, x86 ifuncs, and backward-compatible `.ifunc` aliases.
- Visibility/DSO-local decisions are subtle and depend on relocation model, PIE/PIC, object format, DLL storage class, weak linkage, TLS, MinGW auto-import, PPC64 copy-relocation concerns, and semantic interposition.
- Alias and ifunc validation happens late, after IR aliases are already built; invalid cases are cleaned by replacing uses with poison and erasing aliases.
- CUDA/HIP/OpenMP/SYCL/HLSL paths interleave with ordinary emission, so language-mode changes can alter address spaces, global visibility, and whether declarations are emitted at all.
- `Release()` is dense finalization logic; ordering matters because later steps depend on earlier replacements, deferred emission, metadata population, and runtime finalization.
- The chunk ends mid-variable emission, so any conclusions about complete global variable finalization are necessarily partial.

Study notes:

- Treat `CodeGenModule` as the module-level state machine for Clang IR generation.
- Start with `Release()` to understand final module assembly order.
- Then follow `EmitGlobal()` to see how top-level declarations enter the pipeline.
- Use `GetOrCreateLLVMFunction()` / `GetOrCreateLLVMGlobal()` to study lazy declaration creation, replacement of wrong-typed declarations, and deferred emission triggers.
- For ABI/binary tooling, focus on linkage, visibility, COMDAT, module flags, ctor/dtor emission, ifunc/alias handling, address spaces, and target-specific metadata.
- For sanitizer/CFI work, inspect `CreateKCFITypeId()`, `finalizeKCFITypes()`, `createFunctionTypeMetadataForIcall()`, and `SetLLVMFunctionAttributesForDefinition()`.
