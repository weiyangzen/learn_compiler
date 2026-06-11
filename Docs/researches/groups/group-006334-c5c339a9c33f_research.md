## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFPlatform.cpp`
- Purpose: Implements ORC’s COFF platform layer for Windows-style JIT execution, including synthetic `__ImageBase` setup, per-`JITDylib` runtime wiring, runtime bootstrap, symbol lookup callbacks, initializer pushing, and object-section registration.
- Important symbols/configuration: `COFFHeaderMaterializationUnit` synthesizes a minimal PE/COFF header block and exports `__ImageBase`; `COFFPlatform::Create` validates supported triples, loads the ORC runtime archive, installs aliases, and seeds host dispatch symbols; `requiredCXXAliases` and `standardRuntimeUtilityAliases` define runtime-facing symbol remaps; `supportedTarget` currently accepts only `Triple::x86_64`.
- Dependencies: Uses `ObjectLinkingLayer`, `ExecutionSession`, `StaticLibraryDefinitionGenerator`, `COFFImportFileScanner`, `lookupAndRecordAddrs`, `jitlink::LinkGraph`, COFF object structs, SPS wrapper types, and `COFFVCRuntimeBootstrapper`. It also depends on executor-side wrapper functions such as `__orc_rt_coff_register_jitdylib`.
- Integration role: This is the main bridge between ORC core and the executor-side COFF runtime. The nested `COFFPlatformPlugin` hooks JITLink passes to associate header addresses with `JITDylib`s, preserve initializer sections, and register/deregister section ranges with the runtime.
- Risks: Architecture support is deliberately narrow; `notifyRemoving` is unimplemented and calls `llvm_unreachable`; multiple bootstrap/non-bootstrap branches mean ordering bugs are possible around VC runtime initialization and deferred `JDBootstrapStates`; several maps are shared across async paths and rely on `PlatformMutex` plus session-lock discipline.
- Study notes: Trace `setupJITDylib`, `associateRuntimeSupportFunctions`, and `bootstrapCOFFRuntime` together; the important lifecycle is synthetic header emission -> platform/runtime symbol association -> runtime bootstrap -> later per-object section registration and initializer discovery.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFVCRuntimeSupport.cpp`
- Purpose: Locates and loads MSVC/UCRT libraries into a `JITDylib`, and performs extra initialization required for statically linked VC runtimes.
- Important symbols/configuration: `loadStaticVCRuntime` loads `libvcruntime.lib`, `libcmt.lib`, `libcpmt.lib`, and `libucrt.lib`; `loadDynamicVCRuntime` loads `vcruntime.lib`, `msvcrt.lib`, `msvcprt.lib`, and `ucrt.lib`; both append `ntdll.dll` and `Kernel32.dll` to the imported DLL list. `initializeStaticVCRuntime` resolves and runs `__scrt_*` helpers, then aliases `__run_after_c_init` to `__scrt_dllmain_after_initialize_c`.
- Dependencies: Uses `StaticLibraryDefinitionGenerator::Load`, `COFFImportFileScanner`, `lookupAndRecordAddrs`, `ExecutionSession` executor calls, VFS, and MSVC path discovery helpers from `llvm/WindowsDriver/MSVCPaths.h`.
- Integration role: `COFFPlatform` delegates all VC runtime discovery/loading here, then uses returned imported-library names to call its dynamic-library loader.
- Risks: `DebugVersion` is accepted but unused in visible code; library names and `x64` paths are hard-coded; failure to find toolchains or UCRT surfaces as platform-creation failure; static init ordering is manual and sensitive to symbol availability.
- Study notes: Read this alongside `COFFPlatform` constructor and `setupJITDylib`; the aliasing of `__run_after_c_init` explains why later bootstrap code conditionally calls that symbol.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CompileOnDemandLayer.cpp`
- Purpose: Implements lazy IR compilation by splitting symbols into callable and non-callable sets, compiling the real module into a hidden implementation `JITDylib`, and exposing reexports/stubs from the target `JITDylib`.
- Important symbols/configuration: `CompileOnDemandLayer::emit` partitions `R->getSymbols()` by `Flags.isCallable()`; non-callables become plain `reexports`, callables become `lazyReexports` via `LazyCallThroughManager` and an `IndirectStubsManager`; `setImplMap` installs an optional aliasee-implementation map for stub generation.
- Dependencies: Uses `IRLayer`, `BasicIRLayerMaterializationUnit`, `lazyReexports`, `reexports`, `LazyCallThroughManager`, and `IndirectStubsManagerBuilder`.
- Integration role: This layer sits above a concrete IR-emitting base layer and rewrites symbol exposure so functions compile on first call instead of eagerly.
- Risks: `getPerDylibResources` mutates both target and implementation link orders and assumes the target is first in its own search order with `MatchAllSymbols`; wrong link-order state would break lazy lookup or visibility.
- Study notes: The core mental model is “public stub dylib + private impl dylib.” Follow `getPerDylibResources` to understand why symbol resolution still finds the compiled definitions.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CompileUtils.cpp`
- Purpose: Provides small IR-to-object compilation utilities used by ORC, including object caching support and a per-module `TargetMachine` compiler for concurrent use.
- Important symbols/configuration: `irManglingOptionsFromTargetOptions` currently only forwards `EmulatedTLS`; `SimpleCompiler::operator()` sets `DataLayout` if absent, checks `ObjectCache`, runs MC emission passes, wraps output in `SmallVectorMemoryBuffer`, validates it as an `ObjectFile`, and notifies the cache; `ConcurrentIRCompiler` creates a fresh `TargetMachine` per invocation from `JITTargetMachineBuilder`.
- Dependencies: `TargetMachine`, legacy pass manager, MC emission, `ObjectCache`, `ObjectFile::createObjectFile`, `SmallVectorMemoryBuffer`.
- Integration role: These utilities are the standard “compile IR to object buffer” path feeding lower object-linking layers.
- Risks: Compilation uses legacy pass manager and assumes MC emission support from the target; `cantFail(JTMB.createTargetMachine())` means target-machine creation failures are treated as impossible at this call site.
- Study notes: The most relevant extension points are cache hooks and `JITTargetMachineBuilder`; the file is small but central to eager IR compilation paths.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Core.cpp`
- Purpose: Implements the bulk of ORC’s core runtime model: `ExecutionSession`, `JITDylib`, resource trackers, asynchronous lookup/materialization, reexports, dependency tracking, symbol-state transitions, and task dispatch.
- Important symbols/configuration: `ResourceTracker` owns resource lifetimes; `AsynchronousSymbolQuery` tracks outstanding symbol resolutions; `ReExportsMaterializationUnit` resolves aliases without deadlocking on alias chains; `InProgressLookupState` plus `OL_applyQueryPhase1` / `OL_completeLookup` define the two-phase lookup algorithm; `WaitingOnGraph` integration in `OL_notifyEmitted` and `IL_emit` drives dependency-ready/failure propagation; `ExecutionSession::registerJITDispatchHandlers` binds tag symbols to executor-callable host handlers.
- Dependencies: Pulls in ORC symbol/materialization types, debug printers, `AbsoluteSymbols`, error classes, waiting-on graph logic, and executor process control. It coordinates most higher-level layers and plugins through `Platform`, `ResourceManager`, and task APIs.
- Integration role: This is the ORC state machine. Nearly every higher-level ORC component depends on these contracts for lookup, lazy dispatch, materialization ordering, failure propagation, and cleanup.
- Risks: Concurrency and lifecycle complexity are high. Correctness depends on session-lock discipline, query detach behavior, and careful transition between `NeverSearched`, `Materializing`, `Resolved`, `Emitted`, and `Ready`. Some error paths intentionally degrade into broad `FailedToMaterialize` or placeholder dependency errors.
- Study notes: Read in slices rather than linearly: `ExecutionSession::lookup*`, `JITDylib::define/replace/delegate/resolve/remove`, then `OL_notifyResolved` and `OL_notifyEmitted`. The two-phase lookup flow is the conceptual center of the file.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/DebugUtils.cpp`
- Purpose: Supplies debug-printing helpers for ORC data structures plus a small object-dumping utility.
- Important symbols/configuration: Debug-only `cl::opt`s `debug-orc-print-hidden`, `debug-orc-print-callable`, and `debug-orc-print-data` filter what symbol maps print; overloaded `operator<<` render symbol sets, flags, lookup orders, alias maps, states, and `MaterializationUnit`s; `DumpObjects` writes object buffers to unique `*.o` paths under a dump directory.
- Dependencies: `CommandLine`, `Debug`, filesystem/path helpers, `MemoryBuffer`, and ORC core types.
- Integration role: Used heavily by `LLVM_DEBUG` logging elsewhere in ORC; `DumpObjects` can be inserted into object pipelines for offline inspection.
- Risks: Printing behavior changes under `NDEBUG`; dump-file naming is best-effort and based on existence checks; `IdentifierOverride` and buffer identifiers directly influence output paths.
- Study notes: This file is mostly support code, but understanding its printers makes `Core.cpp` and platform debug traces much easier to interpret.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/CMakeLists.txt`
- Purpose: Defines the `LLVMOrcDebugging` component library and its link requirements.
- Important symbols/configuration: Conditionally links `rt` on Unix hosts with `HAVE_LIBRT`; builds sources `DebugInfoSupport.cpp`, `DebuggerSupport.cpp`, `DebuggerSupportPlugin.cpp`, `ELFDebugObjectPlugin.cpp`, `LLJITUtilsCBindings.cpp`, `PerfSupportPlugin.cpp`, and `VTuneSupportPlugin.cpp`; links components `BinaryFormat`, `DebugInfoDWARF`, `JITLink`, `Object`, `OrcJIT`, `OrcShared`, `Support`, and `TargetParser`.
- Dependencies: Pulls in pthread support via `${LLVM_PTHREAD_LIB}` and optional `${rt_lib}`.
- Integration role: This is the build-unit definition for ORC debugging/profiling support plugins and C bindings.
- Risks: Platform-dependent `rt` linking is host-based, not target-based; omitted sources here would silently exclude features from the library.
- Study notes: Useful as an index of the debugging-related implementation files and their required LLVM subsystems.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebugInfoSupport.cpp`
- Purpose: Preserves ELF DWARF sections through JITLink pruning and reconstructs a `DWARFContext` from a `LinkGraph`.
- Important symbols/configuration: `DWARFSectionNames` is generated from `Dwarf.def`; `preserveDebugSections` marks one live symbol per debug block or creates anonymous live symbols to keep blocks; `createDWARFContext` linearizes section contents into buffers, strips the leading `.` from section names, and builds `DWARFContext::create(...)`.
- Dependencies: `jitlink::LinkGraph`, `SectionRange`, `DWARFContext`, `SmallVectorMemoryBuffer`, and ELF-format assumptions.
- Integration role: Shared helper for profiling/debugging plugins that need source/line info after JITLink has transformed sections.
- Risks: Explicitly ELF-only; `getSectionData` assumes a simple object-style concatenation of section blocks and notes TODOs around alignment/offset handling, so fidelity may be imperfect for more complex layouts.
- Study notes: This file is the canonical source for “how ORC rehydrates DWARF from a linked graph,” and it is reused by both perf and VTune plugins.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupport.cpp`
- Purpose: Exposes one entrypoint, `enableDebuggerSupport`, to install debugger-registration plugins on an `LLJIT`.
- Important symbols/configuration: Requires `ObjectLinkingLayer` specifically; requires a process-symbols `JITDylib`; chooses `ELFDebugObjectPlugin` for ELF and `GDBJITDebugInfoRegistrationPlugin` for MachO; rejects unsupported object formats.
- Dependencies: `LLJIT`, `ObjectLinkingLayer`, `ELFDebugObjectPlugin`, `DebuggerSupportPlugin`.
- Integration role: User-facing convenience API that hides the per-format plugin selection.
- Risks: Only works when LLJIT is using JITLink-backed object linking; COFF is unsupported in this visible code.
- Study notes: This file is thin; the real behavior lives in the selected plugins.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupportPlugin.cpp`
- Purpose: Implements MachO-specific debugger support by synthesizing a compact MachO debug object from a `LinkGraph` and registering it with the GDB JIT interface.
- Important symbols/configuration: `MachODebugObjectSynthesizerBase` preserves `__DWARF,*` sections; `MachODebugObjectSynthesizer<MachOTraits>` collects debug and allocatable non-debug sections, builds a MachO object with stabs and DWARF payloads, emits it into a synthetic `__jitlink_synth_debug_object` section, and schedules a registration alloc action; `GDBJITDebugInfoRegistrationPlugin::Create` resolves the runtime registration symbol name with MachO underscore handling.
- Dependencies: `MachOBuilder`, `DWARFContext`, `DWARFDebugLine`, `LinkGraph` pass hooks, and executor wrapper-call infrastructure.
- Integration role: Installs JITLink passes to preserve debug info pre-prune, synthesize the debug object post-prune, and register it post-fixup.
- Risks: Only MachO graphs are handled here; supported architectures are limited to `x86_64` and `aarch64`; debug section synthesis assumes specific section naming conventions and single-block debug sections during completion.
- Study notes: The file shows a full plugin pattern: scan graph, preserve needed data, synthesize auxiliary object, then attach alloc actions. It is a good reference for custom JITLink metadata plugins.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/ELFDebugObjectPlugin.cpp`
- Purpose: Preserves original ELF object bytes, patches section load addresses after layout, copies the debug object into target memory, and registers it for debugger consumption.
- Important symbols/configuration: `DebugObject` owns staging memory, finalized allocation lifetime, and async communication of target ranges; `notifyMaterializing` copies the raw input ELF object into a read-only `SimpleSegmentAlloc`; `modifyPassConfig` adds a post-allocation pass to patch section headers and finalize the copied object, then a post-fixup pass to move the object under a resource key and queue a registration alloc action.
- Dependencies: `JITLinkMemoryManager`, `SimpleSegmentAlloc`, ELF parsing helpers, `ExecutionSession`, wrapper calls to the bootstrap symbol `rt::RegisterJITLoaderGDBAllocActionName`.
- Integration role: ELF counterpart to MachO debugger support, but implemented by retaining a near-original ELF object instead of synthesizing a new container inside the graph.
- Risks: Contains a FIXME about allocating a separate debug object instead of a graph section; asynchronous finalize/report flow is subtle; section-address patching only updates sections that still exist by name after linking; deregistration is not implemented.
- Study notes: The visible comment’s five-step workflow is accurate and worth following. This file is also a good example of using plugin pass phases plus `notifyFailed`/resource-key hooks to manage auxiliary allocations safely.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/LLJITUtilsCBindings.cpp`
- Purpose: Provides the C API shim for enabling LLJIT debugger support.
- Important symbols/configuration: `DEFINE_SIMPLE_CONVERSION_FUNCTIONS(LLJIT, LLVMOrcLLJITRef)` supplies C/C++ handle conversion; `LLVMOrcLLJITEnableDebugSupport` forwards to `enableDebuggerSupport`.
- Dependencies: `llvm-c/LLJIT.h`, `llvm-c/LLJITUtils.h`, `orc::LLJIT`, and the C++ debugger-support helper.
- Integration role: Makes the debugger-support feature reachable from the public C bindings.
- Risks: Thin wrapper only; behavior and failure modes are inherited entirely from `enableDebuggerSupport`.
- Study notes: Useful mainly for API surface mapping rather than implementation logic.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/PerfSupportPlugin.cpp`
- Purpose: Builds perf JIT registration payloads from linked code and enqueues runtime registration actions so Linux `perf` can attribute JITed code, optionally with DWARF-based source info and unwind data.
- Important symbols/configuration: `createX64EHFrameHeader` fabricates a minimal `.eh_frame_hdr` when absent on ELF/x86_64; `getCodeLoadRecord`, `getDebugInfoRecord`, and `getUnwindingRecord` build perf record structures; `PerfSupportPlugin` constructor/destructor call executor hooks `llvm_orc_registerJITLoaderPerfStart/End`; `modifyPassConfig` adds a post-fixup pass that batches records and schedules `llvm_orc_registerJITLoaderPerfImpl`.
- Dependencies: `DebugInfoSupport`, `lookupAndRecordAddrs`, SPS wrapper serialization for `SPSPerfJITRecordBatch`, DWARF line info, and ELF-only section conventions.
- Integration role: JITLink plugin for perf integration, operating entirely via alloc actions after code layout/fixups are known.
- Risks: ELF-only; unwind support is partial and architecture-sensitive; synthetic `.eh_frame_hdr` logic is x86_64-specific; debug-line address adjustment adds `0x40` based on perf’s recreated ELF header expectations, which is implementation-coupled.
- Study notes: This file is a compact example of turning linked graph metadata into external profiler protocol records.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/VTuneSupportPlugin.cpp`
- Purpose: Registers callable JITed methods, optionally with source/line tables, with Intel VTune’s JIT API and unregisters them on resource removal.
- Important symbols/configuration: `getMethodBatch` walks callable defined symbols, assigns method metadata, optionally queries DWARF line info, and deduplicates strings into a shared table; `modifyPassConfig` assigns contiguous `MethodID`s and schedules a registration wrapper call; `notifyEmitted` moves pending method ID ranges under the materialization resource key; `notifyRemovingResources` optionally calls `llvm_orc_unregisterVTuneImpl`.
- Dependencies: `DebugInfoSupport`, `DWARFContext`, `ExecutionSession` lookup, `ExecutorProcessControl` wrapper calls, and VTune-specific shared SPS types.
- Integration role: Profiling plugin parallel to perf support, but keyed around VTune method IDs and resource-key lifecycle.
- Risks: `Create` expects both register and unregister symbols in the lookup set; method/source line mapping uses symbol offsets and DWARF queries that may be incomplete; plugin state is shared and mutex-protected across async emission/remove paths.
- Study notes: Compare this with `PerfSupportPlugin` to see two different profiler integrations built on the same JITLink plugin/resource-key model.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EHFrameRegistrationPlugin.cpp`
- Purpose: Registers `.eh_frame` ranges with runtime support so unwinding works for JITed code, and deregisters them when allocations are released.
- Important symbols/configuration: `Create` resolves bootstrap symbols `RegisterEHFrameSectionAllocActionName` and `DeregisterEHFrameSectionAllocActionName`; `modifyPassConfig` strips MachO compact unwind sections pre-prune, then adds a post-fixup pass that locates the `.eh_frame` section and appends matching register/deregister alloc actions.
- Dependencies: `JITLink` EH-frame helpers, shared MachO object-format names, and ORC runtime bridge bootstrap symbols.
- Integration role: Generic JITLink plugin for unwind metadata lifecycle, independent of debugger/profiler plugins.
- Risks: Behavior depends on `getEHFrameSection(G)` finding a usable section; MachO handling is opinionated and removes compact-unwind data rather than coexisting with it.
- Study notes: Small file, but important for exception handling and stack unwinding. It is a clean example of using alloc actions for paired registration/deregistration.
