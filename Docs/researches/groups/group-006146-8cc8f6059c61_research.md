## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/toy.cpp`
Full MCJIT-backed Kaleidoscope REPL: lexer/parser/AST/LLVM IR codegen plus command-line options for `-input-IR`, verbosity, prompt suppression, module dumping, lazy compilation, and object caching. Key integration pieces are `BaseHelper`, `MCJITHelper`, `HelpingMemoryManager`, `MCJITObjectCache`, and `parseInputIR`; they let multiple modules cross-resolve symbols, optionally preload IR modules, and compile on demand, but the file still uses raw owning pointers, global mutable state, ad-hoc name legalization/cache file naming, and unsafe `static_cast`-based assignment handling.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/initial/toy.cpp`
Early MCJIT tutorial version of the same language pipeline, with `MCJITHelper` managing one open module plus a list of finalized `ExecutionEngine`s, and codegen driven by global `Builder`, `NamedValues`, and `BinopPrecedence`. It demonstrates cross-module prototype synthesis via `HelpingMemoryManager`, but lacks the later CLI/object-cache/IR-loading features and shows visible rough edges: manual lifetime management, a `main` tail calling `TheHelper->print(errs())` even though only `dump()` exists here, and a duplicate-function path that mixes sanitized and unsanitized names.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/genk-timing.py`
Utility script that generates randomized Kaleidoscope workloads and a `time-toy.sh` harness to compare `toy-mcjit` vs `toy-jit` using `/usr/bin/time`. Important symbols are `TimingScriptGenerator`, `KScriptGenerator`, the call-graph bookkeeping (`calledFunctionTable`, `comprehensiveCalledFunctionTable`, `totalCallsExecuted`), and the `dataSets` matrix; it integrates as benchmark-data generation only, and risks are environment assumptions, unclosed files, nondeterministic output, and recursive call-count growth on dense graphs.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy-jit.cpp`
Single-module non-MCJIT baseline interpreter/JIT used for lazy-compilation timing comparisons, built around `TheModule`, `TheExecutionEngine`, and a per-process `FunctionPassManager`. It shares the same front-end and IR generation shape as the MCJIT versions, but integrates everything into one module, keeps stderr quiet via `MINIMAL_STDERR_OUTPUT`, and has tutorial-era fragility: global state, no object caching/module splitting, and conditional `#ifdef USE_MCJIT` remnants that are only safe because the macro is not enabled here.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy.cpp`
MCJIT variant focused on lazy-ish per-module compilation: each function definition closes the current module before codegen so later `getPointerToFunction`/`getPointerToNamedFunction` can compile only the needed module through `EngineMap` and `compileModule`. It depends on MCJIT/`SectionMemoryManager` and reuses the same parser/codegen as the other toy implementations, but still has raw-pointer ownership, manual module splitting semantics, and a visible sanitized-name inconsistency in `PrototypeAST::Codegen` (`getFunction(Name)` vs `FnName`).

## `sources/llvm-project/llvm/examples/Kaleidoscope/include/KaleidoscopeJIT.h`
Small ORCv2 wrapper for the modern Kaleidoscope tutorials, encapsulating an `ExecutionSession`, `DataLayout`, `MangleAndInterner`, `RTDyldObjectLinkingLayer`, `IRCompileLayer`, and the main `JITDylib`. `Create`, `addModule`, and `lookup` are the main integration surface; it automatically exposes current-process symbols and adds COFF-specific responsibility/flag tweaks, while intentionally omitting higher-level policies like transforms, lazy reexports, caches, or resource-removal helpers.

## `sources/llvm-project/llvm/examples/ModuleMaker/CMakeLists.txt`
Build recipe for the `ModuleMaker` example. It links only `BitWriter`, `Core`, and `Support`, making clear that this example is about IR construction plus bitcode emission rather than JIT or optimization infrastructure.

## `sources/llvm-project/llvm/examples/ModuleMaker/ModuleMaker.cpp`
Minimal “build LLVM IR from scratch” example: constructs a `Module`, `main` function, one basic block, an integer add instruction, then writes bitcode to stdout via `WriteBitcodeToFile`. The important study value is the explicit IR object graph (`Module` -> `Function` -> `BasicBlock` -> `Instruction`); risks are tutorial-era raw `new` ownership and lack of verification/error handling.

## `sources/llvm-project/llvm/examples/OptSubcommand/CMakeLists.txt`
CMake wiring for a TableGen-driven option parser example: `Opts.td` is converted into `Opts.inc` with `-gen-opt-parser-defs`, then the generated header is added privately to `OptSubcommand`. Link components are only `Support` and `Option`, showing this example is about CLI parsing infrastructure, not IR/JIT.

## `sources/llvm-project/llvm/examples/OptSubcommand/Opts.td`
Declarative option schema for the subcommand demo, defining `foo` and `bar` subcommands plus top-level/help/version and per-subcommand `uppercase` / `lowercase` flags. This file is the ABI/configuration source for the generated parser tables; study it as the authoritative visibility model, especially that `lowercase` is only registered for `foo`.

## `sources/llvm-project/llvm/examples/OptSubcommand/llvm-hello-sub.cpp`
Consumes the generated `Opts.inc` tables by building `HelloSubOptTable : GenericOptTable`, parsing args, resolving the active subcommand, printing help, and validating option/subcommand compatibility with `isRegisteredSC`. Integration is pure option-handling logic over TableGen output; notable risks are that invalid subcommand-specific options merely print errors and continue down the branch logic, and the `bar` branch explicitly probes `OPT_lowercase` even though the schema does not register it for `bar`.

## `sources/llvm-project/llvm/examples/OrcV2Examples/CMakeLists.txt`
Top-level aggregator for many ORCv2 sample programs. It has no runtime logic, but its `add_subdirectory` list is the map of supported example themes, and remote debugging is gated on `CMAKE_HOST_UNIX`.

## `sources/llvm-project/llvm/examples/OrcV2Examples/ExampleModules.h`
Shared helper header containing embedded IR text (`Add1Example`) plus inline helpers to parse IR strings/files into `orc::ThreadSafeModule` and to convert `SMDiagnostic` into `Error`. It is a common dependency for most ORCv2 examples, and its main study point is the “module + owned `LLVMContext`” packaging pattern required by ORCv2 concurrency APIs.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITDumpObjects/CMakeLists.txt`
Build file for the object-dumping LLJIT example. Link requirements (`ExecutionEngine`, `IRReader`, `JITLink`, `OrcJIT`, `nativecodegen`) reflect its use of `LLJIT` plus object transform utilities.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITDumpObjects/LLJITDumpObjects.cpp`
Shows how to install `DumpObjects(DumpDir, DumpFileStem)` on `LLJIT`’s object transform layer, then JIT and call `add1`. Important configuration is the trio of CLI flags (`dump-jitted-objects`, `dump-dir`, `dump-file-stem`); integration is straightforward, with risks limited to filesystem/debug-output expectations rather than JIT semantics.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITRemovableCode/CMakeLists.txt`
Build recipe for the resource-tracker/removable-code sample. It links IPO and ScalarOpts even though the visible example code is mostly about ORC resource lifetimes, not optimization.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITRemovableCode/LLJITRemovableCode.cpp`
Demonstrates ORCv2 resource management: create `LLJIT`, create a `JITDylib`, add modules under the default tracker and explicit trackers, then transfer, remove, clear, and finally remove the whole `JITDylib`. The key symbols are `ResourceTrackerSP`, `JD.clear()`, and `removeJITDylib`; study this as the ownership/lifetime model for unloadable JIT code, with the main risk being that symbols/JITDylibs become invalid after removal and the example reports via `dbgs()` only.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithCustomObjectLinkingLayer/CMakeLists.txt`
Build file for the custom object-linking-layer demo. The presence of `JITLink` and `OrcJIT` components signals that it swaps out LLJIT’s default object layer.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithCustomObjectLinkingLayer/LLJITWithCustomObjectLinkingLayer.cpp`
Configures `LLJITBuilder` with a custom `setObjectLinkingLayerCreator` that returns an `ObjectLinkingLayer` backed by JITLink, after detecting the host and forcing `CodeModel::Small`. It integrates cleanly with the shared `Add1Example`; the main study point is builder customization, and the main risk is that custom layer choices can become platform/relocation-model sensitive.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithExecutorProcessControl/CMakeLists.txt`
Build recipe for the example that uses explicit `ExecutorProcessControl` utilities. Link components include `ExecutionEngine` and `OrcJIT`, matching its use of EPC indirection/lazy call-through support.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithExecutorProcessControl/LLJITWithExecutorProcessControl.cpp`
Despite the filename, this is a lazy-reexports demo built around explicit `SelfExecutorProcessControl` and `EPCIndirectionUtils`: it writes a resolver block, creates a lazy call-through manager plus indirect stubs manager, defines lazy reexports for `foo`/`bar`, and executes `entry`. Key integration points are `reenter`, `reportErrorAndExit`, `lazyReexports`, and `ExecutionSession::dump`; study it as the lower-level EPC-backed variant of lazy compilation, with risks around trampoline/error-path complexity and the need to call `EPCIU->cleanup()`.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithGDBRegistrationListener/CMakeLists.txt`
Build file for the debug-registration example. Extra link dependencies (`JITLink`, `OrcTargetProcess`) reflect debugger integration and target-process helpers.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithGDBRegistrationListener/LLJITWithGDBRegistrationListener.cpp`
Creates LLJIT with a custom `RTDyldObjectLinkingLayer` that registers `JITEventListener::createGDBRegistrationListener()` and preserves all sections for debug info, then loads input IR files and runs a chosen entry symbol with `runAsMain`. This is an integration example for debugger visibility rather than code generation policy; risks are explicit platform sensitivity (Linux warning), runtime dependence on debug-info sections, and reliance on user-supplied IR files.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithInitializers/CMakeLists.txt`
Build rule for the initializer/deinitializer example. Linked components are standard ORCv2 pieces plus native codegen for running generated constructors.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithInitializers/LLJITWithInitializers.cpp`
Shows ORCv2 static constructor/destructor handling by loading IR containing `@llvm.global_ctors`, `__cxa_atexit`, and externally defined flags, then binding those flags via `absoluteSymbols` and calling `initialize` / `deinitialize` on the main `JITDylib`. Study this as the ORC-side contract for C++-style init/fini flows; risks are ABI dependence on libc/runtime conventions and the fact that behavior hinges on the embedded IR being well-formed.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithLazyReexports/CMakeLists.txt`
Build file for the local-process lazy reexports example. It links only the components needed for LLJIT plus native codegen.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithLazyReexports/LLJITWithLazyReexports.cpp`
Implements custom laziness using `createLocalIndirectStubsManagerBuilder`, `createLocalLazyCallThroughManager`, `lazyReexports`, and an IR transform that logs modules when they materialize. The important configuration detail is the `_body` renaming of real functions versus exported lazy aliases; risks are the extra indirection machinery and symbol-name discipline required to avoid alias/body collisions.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectCache/CMakeLists.txt`
Build rule for the object-cache example. It links `ExecutionEngine` because the example plugs an `ObjectCache` into the compiler layer rather than only using high-level LLJIT defaults.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectCache/LLJITWithObjectCache.cpp`
Defines `MyObjectCache : ObjectCache`, storing compiled objects in a `StringMap` keyed by `Module::getModuleIdentifier`, and injects it by overriding `setCompileFunctionCreator` to build a `TMOwningSimpleCompiler` with the cache. Integration is demonstrated by running the same JIT twice and seeing the second compilation hit cache; the visible risk is simplistic cache keying/in-memory storage, which is fine for the demo but not robust for content-based reuse.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectLinkingLayerPlugin/CMakeLists.txt`
Build recipe for the object-linking-layer plugin sample. It adds `OrcShared` because the example inspects richer JITLink/link-graph structures.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectLinkingLayerPlugin/LLJITWithObjectLinkingLayerPlugin.cpp`
Demonstrates `ObjectLinkingLayer::Plugin` by defining `MyPlugin`, which injects a `PostPrunePass` to print link-graph structure and logs `notifyEmitted` events, then runs either provided object files or a built-in IR test module. Important study points are `modifyPassConfig`, `jitlink::LinkGraph`, block/edge inspection, and plugin attachment in `setObjectLinkingLayerCreator`; risks are verbosity, reliance on JITLink internals, and the diagnostic nature of the pass rather than production-safe behavior.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithOptimizingIRTransform/CMakeLists.txt`
Build file for the IR-transform optimization demo. IPO and ScalarOpts are linked because the example runs a custom optimization pipeline before compilation.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithOptimizingIRTransform/LLJITWithOptimizingIRTransform.cpp`
Installs `MyOptimizationTransform` on the `IRTransformLayer`, using a legacy module pass manager with `createTailCallEliminationPass` and `createCFGSimplificationPass`, and prints IR before/after optimization. It integrates as a materialization-time transform over the recursive factorial example; the main study note is that ORCv2 transforms can rewrite IR transparently, while risks are that the pipeline is intentionally tiny and debug-output heavy.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/CMakeLists.txt`
Conditional build recipe for the out-of-process remote-debugging example, enabled only when utils and threads are available, and depending on `llvm-jitlink-executor`. Link components show this is both an ORC debugging and target-process integration sample.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/LLJITWithRemoteDebugging.cpp`
Front-end for remote execution/debugging: it accepts IR files, executor location or TCP endpoint, optional remote dylibs, and a debugger wait flag; then it builds `LLJIT` on a `SimpleRemoteEPC`, enables debugger support, loads modules, looks up `main`, and runs it remotely. The big integration role is orchestrating `RemoteJITUtils`, `enableDebuggerSupport`, and `ExecutorProcessControl::runAsMain`; visible risks are strong platform assumptions from the file comment, trust in remote executors/dylibs, and the questionable `fflush(stdin)` before `getchar()`.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/RemoteJITUtils.cpp`
Helper implementations for remote JIT support: `loadDylib`, `findLocalExecutor`, `launchLocalExecutor`, and `connectTCPSocket`, with Unix-only fork/exec/pipe and socket code plus fallback errors on non-Unix builds. This file is the transport/process boundary for the remote-debugging example; risks are manual process/file-descriptor handling, several low-level error paths, and visible brittleness such as socket creation inside the loop using `AI->...` instead of the current `Server->...`.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/RemoteJITUtils.h`
Header declaring the remote-executor utility surface: default executor discovery, local launch, TCP connect, and remote dylib loading. It is the narrow integration contract between the remote-debugging driver and the transport/process helpers, with Unix/non-Unix behavior intentionally hidden behind `Expected`-returning functions.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithThinLTOSummaries/CMakeLists.txt`
Build recipe for the ThinLTO-summary-driven LLJIT example. The `BitReader` dependency is the important signal: this example consumes summary/index bitcode rather than plain IR alone.

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithThinLTOSummaries/LLJITWithThinLTOSummaries.cpp`
Uses a ThinLTO module summary index to find the module defining `main`, configures a matching `LLJIT`, loads every indexed module, and executes `main`; custom `ErrorInfo` classes report duplicate or missing definitions in the summary. Important symbols are `getMainModulePath`, `loadModule`, `DuplicateDefinitionInSummary`, and `DefinitionNotFoundInSummary`; study it as a bridge between ThinLTO metadata and ORCv2 loading, noting that the visible implementation loads all indexed modules rather than pruning to only reachable dependencies.

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsAddObjectFile/CMakeLists.txt`
Build configuration for a C-bindings ORCv2 example that is not otherwise shown in this prompt. The link set (`ExecutionEngine`, `JITLink`, `MC`, `OrcJIT`, `Target`, `nativecodegen`) indicates it is focused on object-file ingestion through the C API rather than C++ helper layers.
