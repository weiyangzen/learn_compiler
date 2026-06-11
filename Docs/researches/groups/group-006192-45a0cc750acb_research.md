## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericDylibManager.h`
- Purpose: `DylibManager` implementation that performs remote dylib loading / symbol lookup by calling executor-side wrapper functions through `ExecutorProcessControl` (EPC). It is explicitly the generic, slower-but-portable fallback for new EPC implementations.
- Important symbols: `SymbolAddrs { Instance, Open, Resolve }`, `CreateWithDefaultBootstrapSymbols`, synchronous `open` / `lookup` wrappers, async `lookupAsync`, and the `DylibManager` overrides `loadDylib` / `lookupSymbolsAsync`.
- Dependencies / integration: builds on `ExecutorProcessControl`, `DylibManager`, shared SPS/remote lookup types, and bootstrap symbols from the executor. The sync lookup helpers are thin adapters over async APIs using `std::promise`.
- Risks / study notes: correctness depends on executor bootstrap symbols matching the expected ABI/SPS signatures; the blocking wrappers can deadlock or add latency if callback dispatching is misconfigured. The header shows no caching or batching beyond the supplied lookup set.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericJITLinkMemoryManager.h`
- Purpose: generic `jitlink::JITLinkMemoryManager` backed by executor RPCs, used when memory allocation/finalization must happen in the executor process.
- Important symbols: `SymbolAddrs { Allocator, Reserve, Initialize, Deinitialize, Release }`, factory overloads `Create(JITDylib&)` / `Create(ExecutionSession&)`, async `allocate` / `deallocate`, private `InFlightAlloc`, and `completeAllocation`.
- Dependencies / integration: depends on `ExecutorProcessControl`, ORC runtime bridge symbol names (`rt::SimpleExecutorMemoryManagerSymbolNames`), and JITLink allocation abstractions. The `SPSSerializationTraits` specialization for `FinalizedAlloc` is ABI-relevant because it defines how finalized allocations cross the process boundary.
- Risks / study notes: header indicates remote lifecycle coupling between allocation and release; serialization currently collapses `FinalizedAlloc` to just its address, so any future metadata expansion would need coordinated ABI changes.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericMemoryAccess.h`
- Purpose: `MemoryAccess` implementation that performs executor memory reads/writes through EPC wrapper calls.
- Important symbols: `FuncAddrs` enumerates every supported primitive/buffer/string read and write entrypoint; each override issues `callSPSWrapperAsync` with explicit SPS signatures and adapts `(Error, Result)` callbacks into `Expected<...>`.
- Dependencies / integration: tightly coupled to `ExecutorProcessControl`, SPS serialization tags from shared ORC runtime types, and `MemoryAccess` async contract. It is the generic remote-memory transport used by higher-level ORC components.
- Risks / study notes: every operation is an RPC with per-call marshalling overhead; all correctness depends on local SPS signatures staying identical to executor-side wrappers. The code is very repetitive, which makes signature drift an obvious maintenance risk.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericRTDyldMemoryManager.h`
- Purpose: `RuntimeDyld::MemoryManager` that allocates/finalizes sections in a remote executor using ORC runtime bootstrap functions, bridging older `RuntimeDyld`-based flows into EPC.
- Important symbols: `SymbolAddrs { Instance, Reserve, Initialize, Release, RegisterEHFrame, DeregisterEHFrame }`, allocation overrides, EH-frame registration hooks, `notifyObjectLoaded`, `finalizeMemory`, plus internal `SectionAlloc` / `SectionAllocGroup`.
- Dependencies / integration: depends on `ExecutorProcessControl`, `RuntimeDyld`, remote address types, and bootstrap symbols. It groups code/RO/RW allocations together so they can be reserved, initialized, and later released coherently.
- Risks / study notes: mutable shared state (`Unmapped`, `Unfinalized`, `FinalizedAllocs`, `ErrMsg`) is protected by a mutex, so ordering matters. EH-frame handling and remote address mapping are the obvious ABI-sensitive areas to inspect in the `.cpp`.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCIndirectionUtils.h`
- Purpose: executor-process version of ORC indirection utilities: indirect stubs, trampoline pool, and lazy call-through management backed by EPC memory/memory-manager services.
- Important symbols: `ABISupport` virtual interface for resolver/trampoline/stub emission, `Create` / `CreateWithABI`, `cleanup`, `writeResolverBlock`, `createIndirectStubsManager`, `getTrampolinePool`, `createLazyCallThroughManager`, and `setUpInProcessLCTMReentryViaEPCIU`.
- Dependencies / integration: composes `ExecutorProcessControl`, `jitlink::JITLinkMemoryManager`, `MemoryAccess`, and target-specific ABI writers supplied through `detail::ABISupportImpl<ORCABI>`. It is the remote analogue of the local utilities in `IndirectionUtils.h`.
- Risks / study notes: lifecycle is explicit: `cleanup` must run before destruction. Resolver block setup is stateful (`ResolverBlockAddr`, `ResolverBlock`, `TP`, `LCTM`), so misordered use is a likely source of bugs.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutionUtils.h`
- Purpose: mixed utility header for ctor/dtor discovery/execution, local C++ runtime overrides, dynamic/static library definition generators, and COFF dllimport stub generation.
- Important symbols: `CtorDtorIterator`, `StaticInitGVIterator`, `CtorDtorRunner`, `LocalCXXRuntimeOverrides{Base}`, `ItaniumCXAAtExitSupport`, `DynamicLibrarySearchGenerator`, `StaticLibraryDefinitionGenerator`, `DLLImportDefinitionGenerator`.
- Dependencies / integration: touches IR (`Module`, globals), archive/object loading, `ObjectLayer`, `ExecutionSession`, `JITDylib`, host `DynamicLibrary`, and JITLink graph generation. These are helper building blocks commonly used by `LLJIT` platform/process-symbol setup.
- Risks / study notes: this file mixes hosted-only features with generic ones; callers need to distinguish in-process assumptions (`LocalCXXRuntimeOverridesBase`). Static-library and DLL-import generators are delayed materialization mechanisms, so lookup order and symbol filtering materially affect behavior.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorProcessControl.h`
- Purpose: core abstraction for interacting with the executor process: target metadata, wrapper/RPC invocation, bootstrap state, default service creation, and entrypoint execution.
- Important symbols: `IncomingWFRHandler`, `RunInPlace`, `RunAsTask`, `JITDispatchInfo`, bootstrap map/symbol accessors, `createDefaultMemoryManager` / `createDefaultDylibMgr` / `createDefaultMemoryAccess`, `runAsMain` / `runAsVoidFunction` / `runAsIntFunction`, raw `callWrapperAsync`, SPS helpers, and `disconnect`.
- Dependencies / integration: central dependency for most remote ORC services. It owns a `SymbolStringPool`, `TaskDispatcher`, target triple/page size/bootstrap maps, and later gets attached to an `ExecutionSession`.
- Risks / study notes: dispatch policy is significant; `RunInPlace` can block listener threads, while `RunAsTask` uses the dispatcher. Bootstrap symbol/value deserialization is ABI-sensitive, and many higher-level generic managers assume these maps are populated correctly.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorResolutionGenerator.h`
- Purpose: `DefinitionGenerator` that resolves symbols out of an executor-side dylib / target process through `DylibManager`.
- Important symbols: `SymbolPredicate`, `AbsoluteSymbolsFn`, two constructors (explicit resolver handle or default target process), static `Load` / `GetForTargetProcess`, and `tryToGenerate`.
- Dependencies / integration: depends on `ExecutionSession`, `DylibManager`, resolver handles from target process control types, and `absoluteSymbols` materialization. It fills the same niche as `DynamicLibrarySearchGenerator`, but for remote/executor lookup.
- Risks / study notes: policy hooks are intentionally narrow: symbol filtering via `Allow`, materialization via `AbsoluteSymbolsFn`. Behavior when `H` is default-constructed is only inferable from the `.cpp`, so resolver-handle semantics merit follow-up.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRCompileLayer.h`
- Purpose: eager IR-to-object compilation layer sitting above an `ObjectLayer`.
- Important symbols: nested abstract `IRCompiler` with stored `IRSymbolMapper::ManglingOptions`, optional `NotifyCompiledFunction`, constructor taking `ExecutionSession`, base object layer, and compiler, plus `emit`.
- Dependencies / integration: extends `IRLayer`, forwards compiled object buffers into an `ObjectLayer`, and is used directly by `LLJIT`. Mangling options are carried by the compiler because symbol scanning/linkage decisions must match codegen configuration.
- Risks / study notes: thread-safety is partially signaled by `IRLayerMutex`; `NotifyCompiled` gives a post-compile hook that can affect layering assumptions. Compilation returns `MemoryBuffer`, so object format ownership/errors are deferred to the lower layer.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRPartitionLayer.h`
- Purpose: lazy-partitioning IR layer that splits a module into smaller submodules based on requested symbols.
- Important symbols: `GlobalValueSet`, `PartitionFunction`, stock policies `compileRequested` / `compileWholeModule`, `setPartitionFunction`, `emit`, and private helpers `cleanUpModule`, `expandPartition`, `emitPartition`.
- Dependencies / integration: builds on `IRLayer`, `SymbolLinkagePromoter`, and direct IR graph traversal (`Function`, `GlobalAlias`, `Instruction`, etc.). It is the partitioning stage used by `LLLazyJIT` before compile-on-demand.
- Risks / study notes: partitioning policy directly affects code size, compile latency, and correctness of dependency closure. `expandPartition` implies symbol reachability analysis; errors there would manifest as missing definitions at materialization time.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRTransformLayer.h`
- Purpose: adapter layer that runs every `ThreadSafeModule` through a caller-supplied transform before handing it to a base `IRLayer`.
- Important symbols: `TransformFunction`, constructor defaulting to `identityTransform`, `setTransform`, `emit`.
- Dependencies / integration: simple compositional layer used inside `LLJIT` for generic IR rewrites and init/deinit helper insertion. The transform is responsible for locking the `ThreadSafeContext`.
- Risks / study notes: locking is explicitly delegated to the transform callback, so misuse can break thread safety. Since transforms can replace the module entirely, downstream symbol/interface assumptions must stay aligned.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/InProcessMemoryAccess.h`
- Purpose: direct `MemoryAccess` implementation for same-process executor access without RPC.
- Important symbols: constructor takes `IsArch64Bit`; all async read/write primitives are declared as overrides.
- Dependencies / integration: minimal dependency surface beyond `MemoryAccess`; intended as the in-process counterpart to `EPCGenericMemoryAccess`.
- Risks / study notes: pointer-width handling is explicit via `IsArch64Bit`, so pointer serialization/writes are architecture-sensitive. Actual safety characteristics depend entirely on the `.cpp`, since this interface can read/write arbitrary process memory.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IndirectionUtils.h`
- Purpose: local-process support for trampolines, compile callbacks, indirect stubs, symbol redirection, and helper IR transformations used by lazy compilation.
- Important symbols: `TrampolinePool`, `LocalTrampolinePool`, `JITCompileCallbackManager`, `LocalJITCompileCallbackManager`, `IndirectStubsManager`, `LocalIndirectStubsManager`, factory helpers, `createIRTypedAddress`, `createImplPointer`, `makeStub`, `SymbolLinkagePromoter`, cloning helpers, `addFunctionPointerRelocationsToCurrentSymbol`.
- Dependencies / integration: combines target ABI writers from `OrcABISupport.h`, `ExecutionSession`, `RedirectableSymbolManager`, IR cloning/mapping, and JITLink relocation patch-up. This is foundational for `LazyReexports` and `LLLazyJIT`.
- Risks / study notes: many APIs are local-only and architecture-dependent. The “best effort” relocation repair utility explicitly warns about silent failure, which is important if studying correctness of stub-based interposition.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITLinkRedirectableSymbolManager.h`
- Purpose: `RedirectableSymbolManager` implementation that synthesizes redirectable symbols using JITLink-generated anonymous pointers and pointer-jump stubs.
- Important symbols: static `Create`, constructor storing `ObjectLinkingLayer`, `MemoryAccess`, creators for anonymous pointers and pointer jump stubs, `emitRedirectableSymbols`, `redirect`, and `StubGraphIdx`.
- Dependencies / integration: depends on target-specific JITLink helper creators selected from the session triple, plus `MemoryAccess` for later pointer updates. Used by lazy reexports / runtime redirection flows on JITLink-based stacks.
- Risks / study notes: architecture support is explicitly conditional; unsupported triples error out. Redirection correctness depends on generated pointer/stub ABI matching the active target.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITLinkReentryTrampolines.h`
- Purpose: emits reentry trampolines via JITLink and exposes a helper to build a JITLink-based `LazyReexportsManager`.
- Important symbols: `EmitTrampolineFn`, `OnTrampolinesReadyFn`, static `Create`, constructor with custom emitter, `emit`, internal `TrampolineAddrScraperPlugin`, `ReentryGraphIdx`, and `createJITLinkLazyReexportsManager`.
- Dependencies / integration: depends on `ObjectLinkingLayer`, JITLink graph/symbol primitives, `ExecutorSymbolDef`, and lazy-reexports infrastructure. It is a JITLink-native replacement for older trampoline allocation schemes.
- Risks / study notes: emission is async and callback-driven; ordering around plugin installation/scraping matters. The exact symbol-address extraction behavior lives in the hidden plugin implementation.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITTargetMachineBuilder.h`
- Purpose: mutable builder for `TargetMachine` configuration tailored to JIT use.
- Important symbols: `detectHost`, `createTargetMachine`, `getDefaultDataLayoutForTarget`, setters/getters for CPU, relocation model, code model, opt level, features, and `TargetOptions`, plus debug-only `JITTargetMachineBuilderPrinter`.
- Dependencies / integration: wraps LLVM target registration/lookup, `SubtargetFeatures`, and `TargetOptions`. `LLJITBuilder` uses it to select compilation defaults and data layout.
- Risks / study notes: comments note that `EmulatedTLS` is set true by default and can be clobbered by `setOptions`; that is easy to miss and materially changes generated code/platform behavior.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LLJIT.h`
- Purpose: high-level prebuilt ORC JIT stacks: eager `LLJIT` and lazy `LLLazyJIT`, plus their builders and platform setup helpers.
- Important symbols: `LLJIT::PlatformSupport`, module/object add/lookup/load APIs, accessors for layers/managers, `LLLazyJIT` COD-specific APIs, `LLJITBuilderState`, builder setter mixins, `LLLazyJITBuilderState`, `ExecutorNativePlatform`, and platform setup functions such as `setUpGenericLLVMIRPlatform`.
- Dependencies / integration: this is the main composition point for `ExecutionSession`, EPC, memory manager, object/IR layers, dynamic/static library generators, platform support, compile threads, and lazy call-through/stubs.
- Risks / study notes: builder state has many mutually constraining options (`EPC` vs `ExecutionSession`, compile threads, concurrent compilation, platform/process-symbol setup). Initialization/deinitialization semantics depend on `PlatformSupport`, so “works without platform” is not universal.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Layer.h`
- Purpose: defines ORC’s abstract IR/object layer interfaces and their basic `MaterializationUnit` wrappers.
- Important symbols: `IRMaterializationUnit`, `IRLayer`, `BasicIRLayerMaterializationUnit`, `ObjectLayer`, `BasicObjectLayerMaterializationUnit`. `IRLayer` exposes `setCloneToNewContextOnEmit`, which is key for concurrency.
- Dependencies / integration: sits above `Core`, `Mangling`, `ThreadSafeModule`, and `MemoryBuffer`. Nearly every ORC pipeline component implements or composes one of these layer interfaces.
- Risks / study notes: discard/materialize behavior is central: upper layers may provide only partial symbol responsibility, and discard mutates symbol flags / init symbol state. Context-cloning is opt-in and directly affects thread-safety/perf tradeoffs.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyObjectLinkingLayer.h`
- Purpose: object-layer adapter that turns function symbols in object files into lazy reexports so the whole object is linked only on first function call.
- Important symbols: constructor with `ObjectLinkingLayer` and `LazyReexportsManager`, overridden `add` and `emit`, plus internal `RenamerPlugin`.
- Dependencies / integration: sits above `ObjectLinkingLayer` and `LazyReexportsManager`; unlike IR partitioning, granularity is whole object, not per-symbol partitioning.
- Risks / study notes: data references are explicitly non-lazy and force immediate linking. The comment notes object-wide linking on first callable use, so compile/link latency can shift to first call unpredictably.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyReexports.h`
- Purpose: complete lazy-callthrough / lazy-reexport infrastructure for ORC, including trampoline management, reexport materialization, runtime-backed manager, and speculative prefetch listener.
- Important symbols: `LazyCallThroughManager`, `LocalLazyCallThroughManager`, `createLocalLazyCallThroughManager`, `LazyReexportsMaterializationUnit`, `LazyReexportsManager` with `Listener`, inline `lazyReexports(...)` helpers, and `SimpleLazyReexportsSpeculator`.
- Dependencies / integration: composes `ExecutionSession`, `TrampolinePool`, `RedirectableSymbolManager`, `JITDylib`, speculation support, and resource tracking. This is the core lazy-compilation dispatch layer used by `LLLazyJIT`.
- Risks / study notes: state is keyed by trampoline addresses and resource keys, so removal/transfer correctness matters. Listener callbacks occur both under and outside the session lock; the comments explicitly warn about stale reexport notifications.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LinkGraphLayer.h`
- Purpose: generic layer abstraction for adding JITLink `LinkGraph`s into an `ExecutionSession`.
- Important symbols: `add`, `emit`, `getInterface`, `getJITSymbolFlagsForSymbol`, and `LinkGraphMaterializationUnit`.
- Dependencies / integration: parallels `ObjectLayer`, but at the JITLink graph level. Used by `LinkGraphLinkingLayer` and any code that materializes synthetic graphs directly.
- Risks / study notes: interface extraction from graph symbols is a key translation boundary from JITLink metadata to ORC symbol flags. The atomic `Counter` suggests generated names/identifiers in implementation.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LinkGraphLinkingLayer.h`
- Purpose: concrete `LinkGraphLayer` that links graphs using JITLink and manages finalized allocations/resources/plugins.
- Important symbols: nested `Plugin` API, constructors with/without owned memory manager, `addPlugin` / `removePlugin`, `emit`, flags `OverrideObjectFlags` and `AutoClaimObjectSymbols`, `calculateDepGroups`, and resource-manager hooks.
- Dependencies / integration: central JITLink execution layer used under `ObjectLinkingLayer`; depends on `jitlink::JITLinkMemoryManager`, plugin pass configuration, and ORC resource tracking.
- Risks / study notes: both configuration flags trade correctness diagnostics for convenience/workarounds. Plugin lifecycle is subtle because removal only affects future links, while in-flight links retain shared pointers.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LoadLinkableFile.h`
- Purpose: normalized loader for relocatable objects / archives / Mach-O universal binaries with up-front architecture/format checks and better error reporting.
- Important symbols: `LinkableFileKind`, `LoadArchives`, and `loadLinkableFile`.
- Dependencies / integration: depends on `MemoryBuffer`, `Triple`, and platform-specific helpers behind the implementation. Used by higher-level archive/object loading utilities.
- Risks / study notes: archive contents are explicitly not individually verified here. Triple completeness matters: missing architecture/format information weakens validation or can cause selection failure for universal binaries.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LookupAndRecordAddrs.h`
- Purpose: helper to resolve a fixed set of symbols once and write their addresses into supplied `ExecutorAddr` storage.
- Important symbols: async and blocking `lookupAndRecordAddrs` overloads, `LookupKind`, `JITDylibSearchOrder`, vector of `(SymbolStringPtr, ExecutorAddr*)`, and `SymbolLookupFlags`.
- Dependencies / integration: depends on `ExecutionSession`, ORC symbol lookup machinery, and optionally weak lookup semantics. Useful for caching runtime/platform support function addresses after startup.
- Risks / study notes: weak lookup mode silently writes zero for missing symbols, so callers must validate before use. Raw pointer outputs mean lifetime/ownership of destination storage is the caller’s problem.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachO.h`
- Purpose: Mach-O-specific loading/validation helpers plus interface extraction and archive-force-loading support.
- Important symbols: `checkMachORelocatableObject`, `loadMachOLinkableFile`, `loadLinkableSliceFromMachOUniversalBinary`, `getMachOSliceRangeForTriple`, `ForceLoadMachOArchiveMembers`, fallback-arch helpers, and `getDylibInterface*`.
- Dependencies / integration: bridges ORC generic loading with Mach-O archives, universal binaries, dylibs, and TAPI files. Used by static/dynamic library support and Mach-O platform features.
- Risks / study notes: CPU fallback matching is configurable, which can materially change slice selection. Object verification is explicit, archive-member verification is contextual.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachOBuilder.h`
- Purpose: low-level templated builder for constructing Mach-O object files/load commands/buffers in memory.
- Important symbols: `writeMachOStruct`, load-command wrapper hierarchy, `MachOBuilder< MachOTraits >`, `Segment`, `Section`, `RelocTarget`, `Reloc`, `layout`, `write`, and concrete traits `MachO64LE`.
- Dependencies / integration: depends on `llvm/BinaryFormat/MachO.h`, endianness helpers, and manual buffer layout. This is binary-tooling code used when ORC needs to synthesize Mach-O objects for debugger/runtime interaction.
- Risks / study notes: buffer offsets, alignment, relocation encoding, and string-table indexing are all handwritten and therefore high-risk for subtle ABI bugs. The builder mutates structs in place and swaps endianness conditionally.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachOPlatform.h`
- Purpose: Mach-O `Platform` implementation that mediates JITDylib lifecycle, ORC runtime integration, Mach-O headers, initializers, EH/TLV/ObjC runtime registration, and platform aliases.
- Important symbols: `MachOJITDylibDepInfo`, `MachOExecutorSymbolFlags`, `HeaderOptions` and nested types, `Create` overloads, `setupJITDylib` / `teardownJITDylib`, `standardPlatformAliases`, internal `MachOPlatformPlugin`, `SimpleMachOHeaderMU`, and many cached runtime function addresses.
- Dependencies / integration: deeply integrated with `ExecutionSession`, `ExecutorProcessControl`, `ObjectLinkingLayer`, Mach-O object synthesis, ORC runtime generators, and JITDylib/resource lifecycle. This is the main platform layer for running Mach-O JIT’d code correctly.
- Risks / study notes: large mutable state maps JITDylibs to headers/pthread keys/init symbols; bootstrap phase handling is especially delicate. Many behaviors depend on runtime symbol availability and alias setup, which the comments call out as caller responsibilities.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Mangling.h`
- Purpose: symbol-name mapping utilities from IR/global values into ORC linker names.
- Important symbols: `MangleAndInterner` and `IRSymbolMapper` with `ManglingOptions { EmulatedTLS }` plus static `add`.
- Dependencies / integration: depends on `ExecutionSession`, `DataLayout`, `ThreadSafeModule`, and IR `GlobalValue`. Used broadly when scanning IR into `MaterializationUnit` symbol tables and when performing user lookups by unmangled name.
- Risks / study notes: `EmulatedTLS` is the key config bit surfaced here; it affects symbol expansion and can make symbol-to-definition mapping non-1:1. Any mismatch between mangling options and codegen target options can cause lookup failures.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MapperJITLinkMemoryManager.h`
- Purpose: `JITLinkMemoryManager` implemented on top of a `MemoryMapper`, allowing address reservation/reuse and delegated mapping/protection mechanics.
- Important symbols: constructor with reservation granularity and mapper, `CreateWithMapper`, `allocate`, `deallocate`, internal `InFlightAlloc`, `AvailableMemory` interval map, `UsedMemory`, and `ReservationUnits`.
- Dependencies / integration: composes JITLink with ORC’s `MemoryMapper` abstraction. Suitable for both in-process and cross-process mapping depending on mapper implementation.
- Risks / study notes: free/used range management is manual and synchronized by `Mutex`; fragmentation/reuse bugs would surface here. Reservation granularity is a tuning/configuration point with direct impact on address-space efficiency.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MaterializationUnit.h`
- Purpose: base abstraction for lazily materializable symbol groups in ORC.
- Important symbols: `Interface { SymbolFlags, InitSymbol }`, `getSymbols`, `getInitializerSymbol`, pure virtual `materialize`, `doDiscard`, and private virtual `discard`.
- Dependencies / integration: fundamental to `JITDylib`/`ExecutionSession` symbol management. Every IR/object/link-graph layer wraps its payload in a `MaterializationUnit`.
- Risks / study notes: discard semantics are important: `doDiscard` updates internal bookkeeping before delegating to subclass cleanup. Init symbols are treated specially and must remain consistent with the symbol map.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MemoryAccess.h`
- Purpose: abstract async/sync API for executor memory reads and writes.
- Important symbols: async callback typedefs, per-width/buffer/string read/write pure virtuals, and blocking convenience wrappers implemented via `std::promise`.
- Dependencies / integration: used by redirection, remote stub management, memory mappers, and platform/runtime helpers. Concrete implementations in this subset are `EPCGenericMemoryAccess` and `InProcessMemoryAccess`.
- Risks / study notes: synchronous wrappers block on async completion and inherit whatever threading model the implementation uses. The API is intentionally low-level and unsafe by design, so callers must get sizes/address provenance right.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MemoryMapper.h`
- Purpose: abstraction for reserving, populating, protecting, deinitializing, and releasing JIT memory regions, with in-process and shared-memory-backed implementations.
- Important symbols: `MemoryMapper::AllocInfo` / `SegInfo`, `reserve`, `prepare`, `initialize`, `deinitialize`, `release`; concrete `InProcessMemoryMapper`; concrete `SharedMemoryMapper` with remote `SymbolAddrs`.
- Dependencies / integration: sits beneath `MapperJITLinkMemoryManager`; `SharedMemoryMapper` additionally depends on EPC and shared-memory transport conventions. `AllocInfo::Actions` carries init/deinit wrapper calls, so this is part of the executor ABI.
- Risks / study notes: reservation/allocation bookkeeping is explicit and synchronized. `SharedMemoryMapper` mixes local shared-memory handles with remote addresses, which is a classic place for lifecycle leaks or stale mappings.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectFileInterface.h`
- Purpose: utilities to derive `MaterializationUnit::Interface` information from object files.
- Important symbols: `addInitSymbol` and `getObjectFileInterface`.
- Dependencies / integration: used by `ObjectLayer` / `BasicObjectLayerMaterializationUnit` to convert raw object buffers into ORC symbol/interface metadata before materialization.
- Risks / study notes: initializer symbol naming is synthesized and must be unique within the interface. Any mismatch between object parsing and later link behavior will show up as symbol-flag/interface inconsistencies.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectLinkingLayer.h`
- Purpose: JITLink-based `ObjectLayer` for relocatable object files.
- Important symbols: constructors, `setReturnObjectBuffer`, inherited `add`/`emit`, and object-buffer `emit` override.
- Dependencies / integration: combines `ObjectLayer` with `LinkGraphLinkingLayer`; this is the standard object base layer under `LLJIT` and several higher-level adapters.
- Risks / study notes: return-buffer plumbing changes ownership semantics after linking; callers relying on object retention need this hook. Otherwise most behavior is inherited from `LinkGraphLinkingLayer`.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectTransformLayer.h`
- Purpose: object-layer analogue of `IRTransformLayer`, allowing object buffers to be rewritten before emission to a base layer.
- Important symbols: `TransformFunction`, constructor, `emit`, `setTransform`.
- Dependencies / integration: composes above an `ObjectLayer` and is exposed by `LLJIT` as the object transformation stage.
- Risks / study notes: transform is optional; absent transform likely forwards directly. Since the transform returns a new `MemoryBuffer`, ownership and identifier preservation are transform responsibilities.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/OrcABISupport.h`
- Purpose: target-ABI support library for ORC trampolines, resolvers, and indirect stubs across many architectures.
- Important symbols: `getIndirectStubsBlockSizes`, `OrcGenericABI`, and concrete ABI classes `OrcAArch64`, `OrcX86_64_{Base,SysV,Win32}`, `OrcI386`, `OrcMips32_{Base,Le,Be}`, `OrcMips64`, `OrcRiscv64`, `OrcLoongArch64`.
- Dependencies / integration: consumed by both local and EPC indirection utilities. Constants like `PointerSize`, `TrampolineSize`, `StubSize`, `ResolverCodeSize`, and emission routines are binary-interface-defining.
- Risks / study notes: this is extremely ABI-sensitive handwritten machine-code support. `OrcGenericABI` explicitly does not support lazy JITing and uses `llvm_unreachable`, so callers must select a real architecture class when lazy features are needed.
