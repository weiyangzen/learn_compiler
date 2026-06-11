## `sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangle.cpp`
- Purpose: main parser for MSVC mangled names, building a demangle AST with `ms_demangle::*Node` types and exposing public entrypoints `llvm::microsoftDemangle` and `llvm::getArm64ECInsertionPointInMangledName`.
- Important symbols: `Demangler::parse`, `demangleType`, `demangleFunctionEncoding`, `demangleTemplateParameterList`, `demangleStringLiteral`, `demangleSpecialIntrinsic`; many helpers classify prefixes (`isPointerType`, `isFunctionType`, `consumeSpecialIntrinsicKind`) and decode compact encodings (`demangleNumber`, `demangleQualifiers`, `demangleCallingConvention`).
- Dependencies/configuration: intentionally standalone from the rest of LLVM except shared demangle support headers (`Demangle.h`, `DemangleConfig.h`, `Utility.h`, node definitions). Uses `ArenaAllocator` and `OutputBuffer` patterns from the demangle library.
- Integration role: converts raw symbol text into a tree consumed by node printers in `MicrosoftDemangleNodes.cpp`; also handles ABI-sensitive MSVC-specific constructs like RTTI names, thunks, local static guards, pointer auth qualifiers, and special table symbols.
- Risks: parsing is prefix-driven and mutates `std::string_view` aggressively, so malformed inputs rely on disciplined `Error` propagation; many paths use `DEMANGLE_UNREACHABLE` under assumptions from classifier helpers; several manglings are explicitly unsupported (`Typeof`, `UdtReturning`); string literal width inference is heuristic for truncated lossy encodings.
- Study notes: follow the pipeline as `parse -> special intrinsic or declarator -> encoded symbol/type`. Backreference handling (`Backrefs`) is central for names, function params, and templates. The file mixes syntax recognition with AST construction, while formatting is deferred to node classes.

## `sources/llvm-project/llvm/lib/Demangle/MicrosoftDemangleNodes.cpp`
- Purpose: pretty-printer for the MSVC demangle AST, turning node trees into C++-like output strings.
- Important symbols: `Node::toString`, `FunctionSignatureNode::outputPre/outputPost`, `PointerTypeNode::outputPre/outputPost`, `VariableSymbolNode::output`, `IntrinsicFunctionIdentifierNode::output`, `SpecialTableSymbolNode::output`.
- Dependencies/configuration: depends on `MicrosoftDemangleNodes.h` and `Utility.h`; formatting is controlled by `OutputFlags` such as `OF_NoCallingConvention`, `OF_NoReturnType`, `OF_NoVariableType`, `OF_NoTagSpecifier`.
- Integration role: this is the rendering half of the demangler. `llvm::microsoftDemangle` in the parser file builds the AST, then calls `AST->output`.
- Risks: correctness depends on C++ declarator-printing order, especially around function pointers, arrays, thunks, cv/ref qualifiers, and member pointers. `outputSpaceIfNecessary` is a small but critical token-spacing heuristic.
- Study notes: the code mirrors C++ declarator grammar by splitting nodes into `outputPre` and `outputPost`. That pattern is the key to understanding how complex nested types print correctly.

## `sources/llvm-project/llvm/lib/Demangle/RustDemangle.cpp`
- Purpose: parser/printer for Rust v0 mangled symbols beginning with `_R`.
- Important symbols: `rustDemangle`, `Demangler::demangle`, `demanglePath`, `demangleType`, `demangleFnSig`, `demangleConst`, `decodePunycode`, `parseBase62Number`, `parseIdentifier`.
- Dependencies/configuration: uses shared demangle utilities (`OutputBuffer`, `ScopedOverride`, `starts_with`) but otherwise is self-contained. Internal state tracks recursion depth, current input position, lifetime binders, and whether output should be suppressed.
- Integration role: provides LLVM’s Rust symbol demangling path parallel to Itanium/MSVC demanglers, including types, traits, impl paths, lifetimes, const generics, and punycode identifiers.
- Risks: backreferences can jump earlier in the same symbol, so the parser carefully suppresses printing during speculative reparsing and bounds recursion with `MaxRecursionLevel`. Invalid binder/lifetime counts are explicitly rejected to avoid excessive output. `parseHexNumber` and base62 parsing are overflow-checked.
- Study notes: the implementation is close to the RFC grammar embedded in comments. The main idea is one-pass parse-and-print rather than AST construction. `LeaveGenericsOpen` exists specifically for dyn-trait associated type bindings.

## `sources/llvm-project/llvm/lib/ExecutionEngine/CMakeLists.txt`
- Purpose: build definition for the `LLVMExecutionEngine` component and its subdirectories.
- Important configuration: component sources are `ExecutionEngine.cpp`, `ExecutionEngineBindings.cpp`, `GDBRegistrationListener.cpp`, `SectionMemoryManager.cpp`, `TargetSelect.cpp`; it depends on `intrinsics_gen` and links against `Core`, `MC`, `Object`, `OrcTargetProcess`, `RuntimeDyld`, `Support`, `Target`, `TargetParser`.
- Conditional integration: shared-library builds link `LLVMRuntimeDyld` publicly; Intel JIT event support, OProfile, and Perf listeners are gated by `LLVM_USE_INTEL_JITEVENTS`, `LLVM_USE_OPROFILE`, and `LLVM_USE_PERF`.
- Integration role: assembles the classic ExecutionEngine stack plus subprojects `Interpreter`, `JITLink`, `MCJIT`, `Orc`, and `RuntimeDyld`.
- Risks: feature surface changes materially with CMake options; profiling/debug listeners are optional and split across subdirectories, so build configuration determines ABI/library availability.

## `sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngine.cpp`
- Purpose: shared implementation for ExecutionEngine subclasses, covering module ownership, symbol/global mapping, constant evaluation, memory initialization, and `EngineBuilder`.
- Important symbols: `ExecutionEngine::Init`, `getMangledName`, `add/update/clearGlobalMapping`, `emitGlobals`, `emitGlobalVariable`, `InitializeMemory`, `getConstantValue`, `StoreValueToMemory`, `LoadValueFromMemory`, `runFunctionAsMain`, `EngineBuilder::create`.
- Dependencies/configuration: relies on LLVM IR types/constants, `DataLayout`, `Mangler`, `DynamicLibrary`, target registry/machine, and JIT interfaces like `MCJITMemoryManager` and `LegacyJITSymbolResolver`. Debug builds default `VerifyModules=true`.
- Integration role: base runtime used by interpreter/JIT implementations. It owns module lists, exposes C++ API behavior consumed by bindings, and bridges IR constants/global state into host memory.
- Risks: several areas are partial or host-assumptive: scalable vectors are explicitly unsupported, some long-double and endian paths are delicate, `getPointerToGlobalIfAvailable(StringRef)` is called while holding the same mutex from another locked method, and constant-expression handling is selective with fatal errors for unsupported opcodes/types.
- Study notes: split the file into three concerns: module/global bookkeeping, constant/value marshalling, and engine construction. `GVMemoryBlock` is a notable lifetime trick: it ties allocated memory to `GlobalVariable` destruction via `CallbackVH`.

## `sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngineBindings.cpp`
- Purpose: C API bindings over `ExecutionEngine`, `GenericValue`, MCJIT configuration, and JIT event listener setup.
- Important symbols: `LLVMCreateExecutionEngineForModule`, `LLVMCreateInterpreterForModule`, `LLVMCreateJITCompilerForModule`, `LLVMCreateMCJITCompilerForModule`, `LLVMRunFunction`, `LLVMRunFunctionAsMain`, `LLVMGetFunctionAddress`, `LLVMCreateSimpleMCJITMemoryManager`.
- Dependencies/configuration: wraps C++ APIs from `ExecutionEngine`, `RTDyldMemoryManager`, `TargetOptions`, and `CodeGenCWrappers`; uses `DEFINE_SIMPLE_CONVERSION_FUNCTIONS` for opaque C handles.
- Integration role: stable FFI layer for tools using `llvm-c/ExecutionEngine.h`; also conditionally provides null constructors for unavailable JIT event listeners based on compile-time macros.
- Risks: ownership transfer is sharp-edged (`LLVMModuleRef` is wrapped into `unique_ptr<Module>` and consumed); `LLVMRemoveModule` ignores the boolean return from `removeModule`; some APIs are stubs (`LLVMFreeMachineCodeForFunction`, `LLVMRecompileAndRelinkFunction`).
- Study notes: MCJIT options handling is defensive against struct-size mismatches across LLVM versions, which is an ABI compatibility pattern worth remembering.

## `sources/llvm-project/llvm/lib/ExecutionEngine/GDBRegistrationListener.cpp`
- Purpose: registers JIT-loaded object files with debuggers via the GDB JIT interface.
- Important symbols: `jit_descriptor`, `jit_code_entry`, `NotifyDebugger`, `GDBJITRegistrationListener::notifyObjectLoaded`, `notifyFreeingObject`, `deregisterObjectInternal`, `JITEventListener::createGDBRegistrationListener`.
- Dependencies/configuration: depends on `JITEventListener`, `ObjectFile`, `LoadedObjectInfo`, `DenseMap`, and global symbols `__jit_debug_descriptor` / `__jit_debug_register_code` provided elsewhere.
- Integration role: debugger integration hook for classic execution-engine JITs; maintains linked-list state expected by GDB and stores debug object ownership in `ObjectBufferMap`.
- Risks: correctness depends on global shared state and strict locking around descriptor/list manipulation. It assumes debug objects returned by `LoadedObjectInfo::getObjectForDebug` remain valid as long as owned here.
- Study notes: the listener is a process-wide singleton specifically because the GDB registration ABI is global. Registration and deregistration operate by mutating a doubly linked list that mirrors `gdb/jit.h`.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/CMakeLists.txt`
- Purpose: build definition for the optional `LLVMIntelJITEvents` component.
- Important configuration: includes parent ExecutionEngine headers and external ITT API headers, builds `IntelJITEventListener.cpp`, links against `CodeGen`, `Core`, `DebugInfoDWARF`, `Support`, `Object`, `ExecutionEngine`, and `IntelJITProfiling`.
- Integration role: wires the VTune listener layer on top of the profiling shim library.
- Risks: assumes `ITTAPI_SOURCE_DIR` is populated and that external headers exist there; build success depends on the profiling subcomponent and external source checkout.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/IntelJITEventListener.cpp`
- Purpose: VTune/ITT JIT event listener implementation for loaded and unloaded JIT object code.
- Important symbols: `IntelJITEventListener`, `IntelIttnotifyInfo`, `notifyObjectLoaded`, `notifyFreeingObject`, `FunctionDescToIntelJITFormat`, `DILineInfoToIntelJITFormat`, `getBackwardCompatibilityMode`.
- Dependencies/configuration: uses `IntelJITEventsWrapper`, `ittnotify.h`, DWARF debug info, object/symbol size utilities, `RuntimeDyld::LoadedObjectInfo`, and the env var `INTEL_JIT_BACKWARD_COMPATIBILITY`.
- Integration role: two behavior modes. Mode `0` reports whole ELF modules/sections via `__itt_module_*_with_sections`; mode `1` uses older per-method `iJIT_NotifyEvent` notifications with line tables from DWARF.
- Risks: code paths are format-sensitive and mostly ELF-specific in modern mode; backward-compat mode stores object/function bookkeeping keyed by raw addresses and assumes symbol/debug info coherence. There is explicit branching on environment configuration rather than compile-time policy.
- Study notes: this file is more about profiler protocol translation than LLVM JIT internals. The two modes reflect an evolution from function-level notifications to richer binary/section registration.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/CMakeLists.txt`
- Purpose: build definition for the Intel JIT profiling support library and bundled ITT sources.
- Important configuration: can clone `https://github.com/intel/ittapi.git`, checks out `v3.18.12`, includes `ittapi/include`, builds `jitprofiling.c` plus `ittnotify_static.c`, and links pthread/dl-related libraries where needed.
- Integration role: vendors the profiling runtime needed by Intel VTune listener code.
- Risks: build is network- and git-dependent if `ittapi` is absent; it mutates the source checkout during configure with `execute_process`, which is unusual for reproducible/offline builds.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/IntelJITEventsWrapper.h`
- Purpose: thin C++ wrapper around Intel `jitprofiling.h` APIs to allow dependency injection for testing.
- Important symbols: `IttEventType`, `IntelJITEventsWrapper`, method-pointer typedefs, wrappers `iJIT_NotifyEvent`, `iJitIttNotifyInfo`, `iJIT_RegisterCallbackEx`, `iJIT_IsProfilingActive`, `iJIT_GetNewMethodID`, `isAmplifierRunning`.
- Dependencies/configuration: directly includes external `jitprofiling.h`; default constructor binds to global Intel API functions, alternate constructor accepts function pointers.
- Integration role: decouples `IntelJITEventListener.cpp` from the concrete profiling library for tests and optional feature probing.
- Risks: `GetNewMethodID` returns `-1` through an unsigned return type when unavailable; `FinalizeThread`/`FinalizeProcess` function pointers are accepted in the constructor but not stored or exposed.
- Study notes: this is a seam for testability rather than a full abstraction layer.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_config.h`
- Purpose: platform/configuration header for the bundled Intel ITT/JIT profiling C implementation.
- Important symbols/configuration: OS/platform/arch macros (`ITT_OS_*`, `ITT_PLATFORM_*`, `ITT_ARCH_*`), calling convention macros (`CDECL`, `STDCALL`, `ITTAPI`), low-level loader/mutex/thread helpers, `__itt_global`, thread/domain/string allocation macros, and build/version constants.
- Dependencies: system headers vary by platform (`windows.h`, `pthread.h`, `dlfcn.h`, `wchar.h`, etc.); includes `ittnotify_types.h`.
- Integration role: normalizes portability details for `jitprofiling.c` and the vendored `ittnotify_static.c`.
- Risks: this is low-level compatibility code with custom atomics, mutex init macros, alias tricks, and platform branching; changes can easily break ABI or portability. The file explicitly preserves upstream style, so local cleanup is discouraged.
- Study notes: treat it as vendored support code. Focus on macro contracts and data structures rather than LLVM coding conventions.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_types.h`
- Purpose: bundled Intel ITT type declarations, mainly group/category IDs.
- Important symbols: `__itt_group_id`, `__itt_group_list`, and the `ITT_GROUP_LIST` macro for generating name tables.
- Integration role: shared type layer used by `ittnotify_config.h` and the profiling runtime.
- Risks: enum values are bitmask ABI constants; accidental edits would break interoperability with external ITT consumers.
- Study notes: small file, mostly static definitions; useful only insofar as profiling APIs classify features by group.

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/jitprofiling.c`
- Purpose: C implementation of Intel’s legacy JIT profiling API loader/shim, dynamically loading the external profiling agent and forwarding events.
- Important symbols: `iJIT_NotifyEvent`, `iJIT_RegisterCallbackEx`, `iJIT_IsProfilingActive`, `FinalizeThread`, `FinalizeProcess`, `iJIT_GetNewMethodID`, `loadiJIT_Funcs`, TLS-backed `ThreadStack`.
- Dependencies/configuration: uses `ittnotify_config.h`, `jitprofiling.h`, platform-specific dynamic loading (`LoadLibrary`/`dlopen`), env vars `INTEL_JIT_PROFILER32/64` and legacy `VS_PROFILER`, plus Android fallback path.
- Integration role: runtime bridge between LLVM’s VTune listener and the external Intel profiling agent. It also emulates call-graph stack IDs per thread for enter/leave notifications.
- Risks: global mutable state (`m_libHandle`, TLS key, `methodID`, `executionMode`) and legacy error handling are fragile; method IDs below 1000 are reserved; `exit(1)` on unexpected thread-exit ordering is harsh; platform-specific loading behavior is dated and environment-driven.
- Study notes: this is vendored legacy compatibility code, not idiomatic LLVM infrastructure. The key behavior is lazy DLL/SO loading plus per-thread virtual stack maintenance for callgraph profiling.
