## `sources/llvm-project/llvm/include/llvm-c/Error.h`
- Purpose: C ABI for LLVM’s `llvm::Error` model, exposing opaque error ownership and typed failure inspection to non-C++ callers.
- Important symbols: `LLVMErrorRef` uses `NULL` as success; `LLVMErrorTypeId` tags runtime error classes; `LLVMGetErrorTypeId`, `LLVMConsumeError`, `LLVMCantFail`, `LLVMGetErrorMessage`, `LLVMGetStringErrorTypeId`, `LLVMCreateStringError`.
- Dependencies/integration: built on `ExternC.h` and `Visibility.h`; meant to pair with other C APIs that return `LLVMErrorRef`, especially ORC/LLJIT APIs in this subset.
- Risks/study notes: ownership is central and destructive operations consume the error (`LLVMConsumeError`, `LLVMGetErrorMessage`); callers must not reuse consumed refs, and must free returned message strings with `LLVMDisposeErrorMessage`.

## `sources/llvm-project/llvm/include/llvm-c/ErrorHandling.h`
- Purpose: process-level fatal-error hooks for LLVM’s C API users.
- Important symbols: `LLVMFatalErrorHandler`, `LLVMInstallFatalErrorHandler`, `LLVMResetFatalErrorHandler`, `LLVMEnablePrettyStackTrace`.
- Dependencies/integration: grouped into the same error-handling docs as `Error.h`, but this is for fatal process behavior rather than recoverable `LLVMErrorRef` values.
- Risks/study notes: these APIs affect global runtime state; installing handlers in embedders or multicomponent tools can create cross-library coordination issues. Pretty stack trace setup also changes crash-time behavior.

## `sources/llvm-project/llvm/include/llvm-c/ExecutionEngine.h`
- Purpose: legacy C bindings for `ExecutionEngine`, interpreter, and MCJIT-style JIT execution.
- Important symbols/config: opaque refs for `LLVMExecutionEngineRef`, `LLVMGenericValueRef`, `LLVMMCJITMemoryManagerRef`; engine creation (`LLVMCreateExecutionEngineForModule`, `LLVMCreateJITCompilerForModule`, `LLVMCreateMCJITCompilerForModule`); `LLVMMCJITCompilerOptions`; runtime invocation (`LLVMRunFunction`, `LLVMRunFunctionAsMain`); address lookup and mapping APIs; custom MCJIT memory-manager callbacks.
- Dependencies/integration: depends on `Target.h`, `TargetMachine.h`, and `Types.h`; bridges modules and targets into executable machine code; `OrcEE.h` explicitly reuses some callback shapes for ORC compatibility.
- Risks/study notes: mixed ownership and error conventions matter: many APIs return `LLVMBool` plus `char **OutError` instead of `LLVMErrorRef`; modules and memory buffers are often transferred into the engine; MCJIT is older than ORC/LLJIT and likely a compatibility layer rather than the preferred forward path.

## `sources/llvm-project/llvm/include/llvm-c/ExternC.h`
- Purpose: macro wrapper for C linkage and Clang strict-prototype diagnostics across C/C++ compilation modes.
- Important symbols: `LLVM_C_EXTERN_C_BEGIN`, `LLVM_C_EXTERN_C_END`, plus `LLVM_C_STRICT_PROTOTYPES_BEGIN/END`.
- Dependencies/integration: nearly every `llvm-c` header in this subset uses it to standardize `extern "C"` and diagnostic behavior.
- Risks/study notes: it is purely preprocessor infrastructure, but it shapes all downstream ABI declarations. The Clang-only `-Wstrict-prototypes` promotion to error can surface declaration quality issues in included headers.

## `sources/llvm-project/llvm/include/llvm-c/IRReader.h`
- Purpose: C entry points for parsing textual LLVM IR from memory buffers into `LLVMModuleRef`.
- Important symbols: `LLVMParseIRInContext` (deprecated, consumes buffer) and `LLVMParseIRInContext2` (non-consuming buffer ownership).
- Dependencies/integration: uses `LLVMContextRef`, `LLVMMemoryBufferRef`, `LLVMModuleRef`; sits at the front of pipelines that later feed linkers, passes, JITs, or codegen.
- Risks/study notes: the old/new functions differ materially in memory-buffer ownership. Parsing errors are returned as human-readable messages that must be disposed via `LLVMDisposeMessage`, not the error APIs from `Error.h`.

## `sources/llvm-project/llvm/include/llvm-c/LLJIT.h`
- Purpose: C bindings for ORC v2 `LLJIT`, positioned as a simpler MCJIT-like ORC interface.
- Important symbols/config: builder/instance refs (`LLVMOrcLLJITBuilderRef`, `LLVMOrcLLJITRef`), builder customization via `LLVMOrcLLJITBuilderSetJITTargetMachineBuilder` and object-linking-layer creator callback, lifecycle APIs (`LLVMOrcCreateLLJIT`, `LLVMOrcDisposeLLJIT`), module/object addition, lookup, and accessors for session, dylib, layers, triple, and datalayout.
- Dependencies/integration: depends on `Error.h`, `Orc.h`, `TargetMachine.h`, `Types.h`; it is a convenience layer over ORC primitives rather than an isolated subsystem.
- Risks/study notes: comments explicitly mark the API experimental and unstable. Ownership transfers are pervasive: builder, `ThreadSafeModule`, and object buffers become owned by LLJIT on success, so caller lifetime mistakes are easy.

## `sources/llvm-project/llvm/include/llvm-c/LLJITUtils.h`
- Purpose: extra LLJIT utility bindings, currently focused on debug-object support.
- Important symbols: `LLVMOrcLLJITEnableDebugSupport`.
- Dependencies/integration: builds directly on `LLJIT.h`; comment states extra link dependency on `libLLVMOrcDebugging.a`.
- Risks/study notes: debug support assumes the executor exposes `llvm_orc_registerJITLoaderGDBAllocAction`; this is an integration contract outside the header itself and a likely failure point in custom executors.

## `sources/llvm-project/llvm/include/llvm-c/Linker.h`
- Purpose: minimal C interface for module linking.
- Important symbols/config: compatibility enum `LLVMLinkerMode` is retained but documented as ineffective; real API is `LLVMLinkModules2`.
- Dependencies/integration: uses `LLVMModuleRef`; intended for IR/module composition before optimization or code generation.
- Risks/study notes: source module is destroyed on link, and diagnostics are not returned directly from the function but are expected through LLVM’s diagnostic handler infrastructure.

## `sources/llvm-project/llvm/include/llvm-c/Object.h`
- Purpose: C API for binary/object-file inspection and iteration across sections, symbols, and relocations.
- Important symbols/config: `LLVMBinaryType` classification enum; creation/lifetime APIs for `LLVMBinaryRef`; iterators for sections/symbols/relocations; accessor functions for names, sizes, addresses, contents, and relocation metadata; Mach-O universal-binary slice extraction; deprecated object-file aliases kept for compatibility.
- Dependencies/integration: depends on `Types.h`, `Visibility.h`, and `llvm/Config/llvm-config.h`; this is the main binary-introspection surface for tools that already operate on `LLVMMemoryBufferRef`.
- Risks/study notes: many APIs return shallow copies over backing buffers, so buffer lifetime remains the caller’s responsibility. The header mixes modern `LLVMBinaryRef` APIs with deprecated `LLVMObjectFileRef` entry points, which matters for compatibility-sensitive bindings.

## `sources/llvm-project/llvm/include/llvm-c/Orc.h`
- Purpose: the main C binding surface for ORC v2 JIT infrastructure.
- Important symbols/config: a large graph of opaque refs for execution sessions, symbol pools, JITDylibs, materialization units/responsibilities, resource trackers, thread-safe contexts/modules, object/IR transform layers, stubs/call-through managers, and dump utilities. Key structs encode symbol flags/maps/search orders and dependency graphs. Core APIs cover lookup, symbol interning/refcounting, JITDylib creation and definition, custom definition generators, custom materialization units, resource tracking, thread-safe module/context management, target-machine builder detection, layer emission/transforms, and dump-object helpers.
- Dependencies/integration: depends on `Error.h`, `TargetMachine.h`, `Types.h`; `LLJIT.h` and `OrcEE.h` are thinner layers on top of this substrate.
- Risks/study notes: this header is ownership-heavy and callback-heavy. Many functions transfer ownership of arrays, symbol entries, modules, or buffers; refcount discipline for `LLVMOrcSymbolStringPoolEntryRef` and `LLVMOrcResourceTrackerRef` is easy to get wrong. Comments repeatedly mark parts of the API as experimental and likely to change.

## `sources/llvm-project/llvm/include/llvm-c/OrcEE.h`
- Purpose: ORC utilities specifically tied to `ExecutionEngine`/RuntimeDyld-style object linking.
- Important symbols/config: constructors for object-linking layers backed by in-process memory manager, `SectionMemoryManager`, reserve-allocation mode, or MCJIT-memory-manager-like callbacks; `LLVMOrcRTDyldObjectLinkingLayerRegisterJITEventListener`.
- Dependencies/integration: combines `Error.h`, `ExecutionEngine.h`, `Orc.h`, `TargetMachine.h`, `Types.h`; this is the bridge for migrating older MCJIT-style allocation hooks into ORC-based stacks.
- Risks/study notes: comments explicitly warn that registering a JIT event listener requires the layer to actually be an `RTDyldObjectLinkingLayer`; otherwise behavior is undefined. Callback contracts differ slightly from MCJIT and create per-object contexts, which affects teardown assumptions.

## `sources/llvm-project/llvm/include/llvm-c/Remarks.h`
- Purpose: public C interface for parsing and inspecting optimization remarks.
- Important symbols/config: `REMARKS_API_VERSION`, `LLVMRemarkType`, opaque refs for strings/debugloc/args/entries/parsers, YAML and bitstream parser constructors, iteration over remarks and arguments, parser error inspection, and `LLVMRemarkVersion`.
- Dependencies/integration: depends on generic LLVM C types and `Visibility.h`; this is a diagnostics/analysis API rather than a core IR mutation interface.
- Risks/study notes: string refs are length-bearing and not guaranteed NUL-terminated. Multiple lifetimes are layered: parser-owned error strings live until parser disposal, remark-owned iterators live only while the remark is alive, and entries themselves must be explicitly disposed.

## `sources/llvm-project/llvm/include/llvm-c/Support.h`
- Purpose: miscellaneous support-library C APIs for dynamic library loading, command-line parsing, and symbol registration/lookup.
- Important symbols: `LLVMLoadLibraryPermanently`, `LLVMParseCommandLineOptions`, `LLVMSearchForAddressOfSymbol`, `LLVMAddSymbol`.
- Dependencies/integration: lightweight header over support/runtime facilities; useful with JIT flows that need process symbol exposure or explicit symbol injection.
- Risks/study notes: `LLVMParseCommandLineOptions` is intentionally unstable in behavior across LLVM versions except for signature. Library loading and symbol tables are global process state, so use from embedders can have nonlocal effects.

## `sources/llvm-project/llvm/include/llvm-c/Target.h`
- Purpose: C interface for target registration/initialization and `DataLayout`-style target data queries.
- Important symbols/config: generated per-target init declarations from `Targets.def`, `AsmPrinters.def`, `AsmParsers.def`, `Disassemblers.def`; inline “initialize all” and “initialize native” helpers; `LLVMTargetDataRef` and layout/alignment/size query functions; deprecated global-context intptr helpers plus context-aware replacements.
- Dependencies/integration: depends on `Deprecated.h`, `Types.h`, `Visibility.h`, and `llvm-config.h`; foundational for codegen, JIT setup, and ABI-sensitive size/layout computations.
- Risks/study notes: availability of native-target helpers is compile-time-configured via macros like `LLVM_NATIVE_TARGET`; callers must handle failure when support is not built in. The header exposes both current and deprecated APIs, signaling active migration around context usage.

## `sources/llvm-project/llvm/include/llvm-c/TargetMachine.h`
- Purpose: C bindings for target discovery and `TargetMachine` construction/configuration/emission.
- Important symbols/config: `LLVMTargetRef`, `LLVMTargetMachineRef`, `LLVMTargetMachineOptionsRef`; enums for optimization level, relocation model, code model, output file type, and GlobalISel abort mode; APIs for target lookup, capability queries, option setters, machine creation, triple/CPU/feature retrieval, data-layout creation, code emission to file or memory buffer, host triple/CPU detection, and analysis-pass injection.
- Dependencies/integration: builds directly on `Target.h` and `Types.h`; feeds both static codegen and JIT target setup, and is consumed by `LLJIT`/`Orc` builder APIs.
- Risks/study notes: there are two configuration styles: old monolithic `LLVMCreateTargetMachine` and newer options-object-based construction. Returned strings and memory buffers require explicit cleanup, and emission APIs still use `char **ErrorMessage` rather than `LLVMErrorRef`.

## `sources/llvm-project/llvm/include/llvm-c/Transforms/PassBuilder.h`
- Purpose: C interface to LLVM’s new pass manager via pass-pipeline strings.
- Important symbols/config: `LLVMPassBuilderOptionsRef`; `LLVMRunPasses`, `LLVMRunPassesOnFunction`; option setters for verifier, debug logging, AA pipeline, loop/vectorization/unrolling knobs, LICM caps, call-graph profiling, merge-functions, and inliner threshold.
- Dependencies/integration: depends on `Error.h`, `TargetMachine.h`, `Types.h`, `Visibility.h`; intended to run optimization/analysis pipelines over modules or functions using the same textual pipeline format as `opt -passes=...`.
- Risks/study notes: `LLVMPassBuilderOptionsSetAAPipeline` does not copy the provided string, so caller lifetime must outlive the options object. `LLVMRunPasses*` returns `LLVMErrorRef`, aligning this API with the newer error model rather than `LLVMBool`.

## `sources/llvm-project/llvm/include/llvm-c/Types.h`
- Purpose: central declaration point for LLVM C API opaque reference types and `LLVMBool`.
- Important symbols: opaque refs for memory buffers, contexts, modules, types, values, blocks, metadata, builders, pass managers, uses, attributes, diagnostics, comdats, JIT event listeners, binaries, debug records, and more.
- Dependencies/integration: depends only on `DataTypes.h` and `ExternC.h`; virtually every other `llvm-c` header in this subset depends on it.
- Risks/study notes: the comments explain the core design constraint: C callers see base opaque pointers even when functions semantically require specific subclasses. That means type correctness is largely contract-based and validated in implementation, not by the C type system.

## `sources/llvm-project/llvm/include/llvm-c/Visibility.h`
- Purpose: export/visibility macro definitions for the LLVM C API.
- Important symbols/config: `LLVM_C_ABI`, conditional on `LLVM_ENABLE_LLVM_C_EXPORT_ANNOTATIONS`, `LLVM_BUILD_STATIC`, `_WIN32`, `LLVM_EXPORTS`, and compiler `visibility` attribute support.
- Dependencies/integration: includes `llvm/Config/llvm-config.h`; every exported `llvm-c` declaration uses this macro.
- Risks/study notes: ABI/export behavior is build-configuration-sensitive. The special `LLVM_ABI_GENERATING_ANNOTATIONS` guard and the TODO note indicate this area is transitional and tied to broader export-annotation cleanup.

## `sources/llvm-project/llvm/include/llvm-c/blake3.h`
- Purpose: public C interface for LLVM’s vendored BLAKE3 implementation, with `llvm_`-prefixed symbols to avoid clashes.
- Important symbols/config: version/size constants (`LLVM_BLAKE3_VERSION_STRING`, key/out/block/chunk/depth sizes), exposed state structs `llvm_blake3_chunk_state` and `llvm_blake3_hasher`, init/update/finalize/reset functions including keyed and derive-key modes.
- Dependencies/integration: standalone except for `Visibility.h`, `stddef.h`, and `stdint.h`; unlike most files here it is not opaque and exposes concrete state layout.
- Risks/study notes: the header explicitly says the chunk-state struct is a private implementation detail but must remain visible because it is embedded in the hasher struct. That makes binary layout stability relevant for consumers embedding the struct directly.

## `sources/llvm-project/llvm/include/llvm-c/lto.h`
- Purpose: public C API for full LTO and ThinLTO workflows over LLVM bitcode/object inputs.
- Important symbols/config: `LTO_API_VERSION 30`; symbol-attribute, debug-model, and PIC-model enums; opaque module/codegen/input refs; module loaders from files, memory, fds, and context-specific constructors; symbol/introspection APIs; diagnostics handler; codegen configuration and compile/optimize entry points; ThinLTO generator/process/query APIs; cache-control knobs.
- Dependencies/integration: uses `ExternC.h`, standard C/C++ headers, and platform `off_t`; this is a separate public surface from the generic `llvm-c` APIs and is ABI-versioned explicitly.
- Risks/study notes: many APIs rely on implicit global error state via `lto_get_error_message()` rather than explicit error objects. Context compatibility rules are strict: some modules are thread-safe/local-context only and must not be mixed into a shared `lto_code_gen_t`. The API also contains longstanding compatibility baggage and typoed comments, which suggests maturity but also historical layering.

## `sources/llvm-project/llvm/include/llvm/ABI/FunctionInfo.h`
- Purpose: C++ ABI-lowering model for function return/argument passing decisions after frontend types have been translated into ABI types.
- Important symbols/config: `ArgInfo` with `Kind` (`Direct`, `Extend`, `Indirect`, `Ignore`) and flags for sign/zero extension, byval, and realignment; `ArgEntry`; `FunctionInfo` storing return info, trailing `ArgEntry` array, calling convention, and optional variadic required-arg count.
- Dependencies/integration: depends on `llvm/ABI/Types.h`, `ArrayRef`, `CallingConv`, `Alignment`, `Casting`, `TrailingObjects`; consumed by `TargetInfo::computeInfo` and likely by frontends/lowerers mapping ABI decisions back to IR.
- Risks/study notes: invariants are enforced via assertions, not type-level separation: indirect args require alignment, extend only applies to integer ABI types, and direct offsets are meaningful only for direct/extend cases. The trailing-objects allocation pattern means `create(...)` is essential; stack/manual construction is not the intended path.

## `sources/llvm-project/llvm/include/llvm/ABI/IRTypeMapper.h`
- Purpose: maps ABI library type representations (`llvm::abi::Type`) back into LLVM IR `llvm::Type`.
- Important symbols: `IRTypeMapper`, `convertType`, per-kind helpers for arrays/vectors/records/complex/member pointers, cache management via `clearCache`, and struct/padding construction helpers.
- Dependencies/integration: depends on `llvm/ABI/Types.h`, `DenseMap`, and forward-declared IR context/layout types; it is the bridge between ABI classification results and actual IR-building types.
- Risks/study notes: the type cache is keyed by ABI type pointer identity, so the lifetime/stability of `abi::Type` instances matters. Record reconstruction needs `DataLayout`, making padding and alignment-sensitive behavior central.

## `sources/llvm-project/llvm/include/llvm/ABI/TargetInfo.h`
- Purpose: abstract target-specific ABI policy layer over `FunctionInfo`.
- Important symbols/config: `RecordArgABI` enum, `ABICompatInfo` feature flags for compatibility behavior, abstract `TargetInfo::computeInfo`, helper predicates (`isPassByRef`, `isPromotableInteger`, `isAggregateTypeForABI`, `getNaturalAlignIndirect`, `getRecordArgABI`), and factory `createBPFTargetInfo`.
- Dependencies/integration: depends on `FunctionInfo.h` and `Types.h`; this is the policy engine that fills `FunctionInfo` based on ABI rules for a target.
- Risks/study notes: compatibility knobs are explicit but currently mostly default-only; `fromVersion` is a TODO stub, so versioned ABI emulation is not yet implemented here. Only BPF has a visible factory in this subset, so target coverage is not inferable from this header alone.

## `sources/llvm-project/llvm/include/llvm/ABI/Types.h`
- Purpose: defines the ABI library’s own type system, mirroring ABI-relevant frontend type properties independently of LLVM IR types.
- Important symbols/config: `TypeKind`; base `Type` with size/alignment helpers; concrete `VoidType`, `ComplexType`, `IntegerType`, `FloatType`, `PointerType`, `MemberPointerType`, `ArrayType`, `VectorType`, `RecordType`; `FieldInfo`, `StructPacking`, `RecordFlags`; `TypeBuilder` using `BumpPtrAllocator`.
- Dependencies/integration: depends on LLVM ADT/support utilities like `APFloat`, `ArrayRef`, `BitmaskEnum`, `Alignment`, `Allocator`, `TypeSize`; this is the core model consumed by `FunctionInfo`, `TargetInfo`, and `IRTypeMapper`.
- Risks/study notes: many methods assume fixed-size semantics in places (`isZeroSize`, some `getFixedValue` use), so scalable-size handling deserves attention when reading implementations. `TypeBuilder` owns type lifetime through bump allocation, which fits cache/pointer-identity usage elsewhere but makes objects arena-bound.

## `sources/llvm-project/llvm/include/llvm/ADT/ADL.h`
- Purpose: small utility layer for invoking `begin`/`end`/`rbegin`/`rend`/`swap`/`size` via ADL in a controlled LLVM namespace API.
- Important symbols: `SameType` SFINAE helper, `adl_begin`, `adl_end`, `adl_rbegin`, `adl_rend`, `adl_swap`, `adl_size`, and `detail::IterOfRange` / `ValueOfRange` aliases.
- Dependencies/integration: depends only on standard headers; a generic ADT utility usable throughout LLVM template code.
- Risks/study notes: this is header-only and constexpr-heavy. Its role is subtle but important for range-generic code, especially where unqualified calls need both `std::` fallbacks and ADL participation.

## `sources/llvm-project/llvm/include/llvm/ADT/APFixedPoint.h`
- Purpose: arbitrary-precision fixed-point semantics and value operations, analogous to `APInt`/`APSInt`/`APFloat`.
- Important symbols/config: `FixedPointSemantics` encodes width, LSB weight/scale, signedness, saturation, and unsigned padding; dense-map/hash support; `APFixedPoint` wraps `APSInt` plus semantics and provides conversion, arithmetic, shifts, negation, integer/float conversion, string/print, comparison, extrema/epsilon, and constructors from int/float values.
- Dependencies/integration: depends on `APSInt`, hashing, `SmallString`, `raw_ostream`, and forward `APFloat`/`fltSemantics`; suitable for constexpr-like semantic reasoning in frontends or constant evaluation.
- Risks/study notes: semantics are richer than “legacy” fixed-point assumptions, and the header calls that out with `isValidLegacySema()`. Saturation, padding-bit behavior, and overflow reporting are part of the contract, so reading implementation details would be necessary before relying on arithmetic edge cases.
