## `sources/llvm-project/llvm/lib/Passes/PassBuilderPipelines.cpp`
- Purpose: central implementation of LLVM new-pass-manager pipeline construction. It wires default per-function, per-module, ThinLTO, FullLTO, FatLTO, and `O0`/`O1`/`O2`/`O3` optimization pipelines, plus default AA construction.
- Important symbols/configuration: many hidden `cl::opt` toggles shape pipeline contents at runtime, including `EnableModuleInliner`, `EnableMergeFunctions`, `EnableLoopInterchange`, `EnableUnrollAndJam`, `EnableHotColdSplit`, `RunNewGVN`, `AttributorRun`, `UseInlineAdvisor`, and PGO/context-profile controls. `PipelineTuningOptions` copies global flags into per-builder defaults. `isLTOPreLink`/`isThinLTOPostLink` helpers drive phase-specific scheduling.
- Core builders: `buildFunctionSimplificationPipeline`, `buildModuleSimplificationPipeline`, `buildModuleOptimizationPipeline`, `buildInlinerPipeline`, `buildModuleInlinerPipeline`, `buildPerModuleDefaultPipeline`, `buildThinLTODefaultPipeline`, `buildLTODefaultPipeline`, and `buildO0DefaultPipeline`. Callback invokers like `invokePeepholeEPCallbacks` expose extension points for frontends/plugins.
- Dependencies: depends on almost every major IR transform family, PGO/sample-profile/memprof/context-profile passes, coroutine passes, OpenMP IPO, alias analyses, and `TargetMachine` hooks. It also relies on external command-line opts declared elsewhere such as `UseCtxProfile` and `EnableMemProfContextDisambiguation`.
- Integration role: this is the policy layer between pass definitions and actual optimization execution. `PassRegistry.def` exposes names; this file decides default ordering, phase gating, and pass combinations used by `opt`, Clang, and LTO flows.
- Risks: pass ordering is fragile and explicitly historical in places; many comments note questionable placement. Hidden flags can materially alter behavior. Phase-specific PGO/LTO exceptions are easy to regress. Some analyses are deliberately invalidated/re-required, so preservation mistakes can cause subtle miscompiles or compile-time regressions.
- Study notes: follow one end-to-end path first, e.g. `buildPerModuleDefaultPipeline(O2, None)` or `buildThinLTODefaultPipeline`. Track where simplification ends and optimization begins, then compare `O1` vs higher levels, and non-LTO vs ThinLTO/FullLTO differences. The callback sites are the main plugin/frontend customization seams.

## `sources/llvm-project/llvm/lib/Passes/PassRegistry.def`
- Purpose: X-macro registry for new-pass-manager analyses, passes, parameterized passes, and callback pseudo-passes. It is the canonical textual pipeline name map.
- Important symbols/configuration: macro groups `MODULE_ANALYSIS`, `MODULE_PASS`, `MODULE_PASS_WITH_PARAMS`, `CGSCC_*`, `FUNCTION_*`, `LOOP*`, and callback macros define how includers materialize registries. Aliases like `"default"`, `"thinlto"`, `"lto"`, and `"fatlto-pre-link"` directly call `PassBuilder` pipeline builders after `setupOptionsForPipelineAlias(PTO, ...)`.
- Dependencies: tightly coupled to `PassBuilder`; many entries instantiate passes with `TM`, `PGOOpt`, or `PTO` captured from the including context. Parameter parsers such as `parseSimplifyCFGOptions` and `parseLoopUnrollOptions` are part of the textual pipeline frontend.
- Integration role: this bridges user-facing pipeline strings to concrete pass objects. It also registers analysis names used by debugging/printing and callback entry points like `"peephole-callbacks"` and `"optimizer-last-callbacks"`.
- Risks: because this is macro-expanded in different contexts, errors can be nonlocal and hard to trace. Name stability matters for tooling and tests. Some aliases embed policy choices that must stay aligned with `PassBuilderPipelines.cpp`; drift would create confusing differences between default builders and textual aliases.
- Study notes: read it as a catalog, not procedural logic. Focus first on alias entries near `"default"`/`"thinlto"`/`"lto"` and on parameterized passes, because those explain how `opt -passes=` strings map to the builders in `PassBuilderPipelines.cpp`.

## `sources/llvm-project/llvm/lib/Passes/StandardInstrumentations.cpp`
- Purpose: implementation of standard pass-instrumentation features for the new pass manager: IR printing, changed-IR reporting, pass/analysis tracing, opt-bisect gating, verify-each, crash IR capture, timing, and CFG-preservation validation.
- Important symbols/configuration: many `cl::opt` flags control behavior, including `VerifyAnalysisInvalidation`, `PrintChangedBefore`, `PrintOnCrash`, `PrintPassNumbers`, `IRDumpDirectory`, `DroppedVarStats`, `TestChanged`, and dot-CFG settings. `unwrapIR`, `unwrapModule`, `getIRName`, and `unwrapAndPrint` normalize mixed IR-unit handling.
- Main classes: `ChangeReporter` and `TextChangeReporter` are generic before/after diff frameworks; `IRChangedPrinter`, `IRChangedTester`, `InLineChangePrinter`, and `DotCfgChangeReporter` specialize reporting. `PrintIRInstrumentation`, `PrintPassInstrumentation`, `OptNoneInstrumentation`, `OptPassGateInstrumentation`, `VerifyInstrumentation`, `PreservedCFGCheckerInstrumentation`, `TimeProfilingPassesHandler`, and `PrintCrashIRInstrumentation` register concrete PIC callbacks. `StandardInstrumentations` aggregates them.
- Dependencies: uses `PassInstrumentationCallbacks`, IR/CGSCC/Loop/MIR types, verifier infrastructure, structural hashing, graph writer, signal handling, filesystem/process APIs, and system `dot` for CFG diff PDFs.
- Integration role: this is the observability and safety layer around pass execution. It does not schedule passes, but it can print, block, verify, diff, or time almost every pass/analysis event once registered with PIC.
- Risks: instrumentation can be expensive, especially structural hashing, CFG diffing, verification, and file output. Several behaviors depend on correct before/after stack discipline. `PreservedCFGCheckerInstrumentation` can intentionally hard-fail if passes overstate preservation. Crash-printing relies on global static state.
- Study notes: start from `StandardInstrumentations::registerCallbacks`, then inspect each instrumentation class’s `registerCallbacks`. The generic `Any`-based IR unwrapping and filtering logic is foundational. The CFG checker is particularly important for understanding how LLVM enforces analysis-preservation contracts in debug builds.

## `sources/llvm-project/llvm/lib/Plugins/CMakeLists.txt`
- Purpose: declares the `LLVMPlugins` component library build.
- Important symbols/configuration: `add_llvm_component_library(LLVMPlugins PassPlugin.cpp LINK_COMPONENTS Support)`.
- Dependencies: only links `Support`, consistent with `PassPlugin.cpp` using dynamic library and error/raw_ostream support.
- Integration role: isolates plugin-loading support into a dedicated LLVM library component.
- Risks: minimal here; build linkage is intentionally small, so future code added to `PassPlugin.cpp` must stay within available component deps or update CMake.
- Study notes: this file is purely build wiring; the actual plugin ABI behavior is in `PassPlugin.cpp`.

## `sources/llvm-project/llvm/lib/Plugins/PassPlugin.cpp`
- Purpose: runtime loader for new-pass-manager plugins.
- Important symbols/configuration: `PassPlugin::Load` opens a shared library with `sys::DynamicLibrary::getPermanentLibrary`, resolves `llvmGetPassPluginInfo`, calls it, and validates `APIVersion` against `LLVM_PLUGIN_API_VERSION`.
- Dependencies: depends on `llvm/Plugins/PassPlugin.h`, `sys::DynamicLibrary`, LLVM error machinery (`Expected`, `StringError`), and the plugin ABI contract implied by `llvmGetPassPluginInfo`.
- Integration role: this is the ABI boundary between LLVM core and external pass plugins. Successful loads return a `PassPlugin` carrying filename, library handle, and plugin metadata/callbacks.
- Risks: uses raw symbol lookup and reinterpret-cast of the entry point, so ABI/version mismatches are fatal at load time. Legacy plugins without the new entry point are explicitly rejected. `getPermanentLibrary` keeps the library loaded for process lifetime.
- Study notes: the important contract is not algorithmic but ABI-level: plugin authors must export `llvmGetPassPluginInfo` and match the current API version. This file is the minimal enforcement point.

## `sources/llvm-project/llvm/lib/ProfileData/CMakeLists.txt`
- Purpose: builds `LLVMProfileData` and conditionally enables OpenCSD-backed ETM trace decoding support.
- Important symbols/configuration: library sources cover instrumented profiles, sample profiles, memprof, context profiles, correlators, writers/readers, and summary builders. OpenCSD controls include `LLVM_ENABLE_OPENCSD`, forced cache var `LLVM_HAVE_OPENCSD`, and minimum version `LLVM_OPENCSD_MIN_VERSION` set to `1.5.4`.
- Dependencies: core link components include `BitstreamReader`, `Core`, `Object`, `Support`, `Demangle`, `Symbolize`, DWARF libs, and `TargetParser`. Optional external deps are `opencsd_c_api`/`opencsd` libraries plus headers.
- Integration role: this is the build-time hub for LLVM’s profile-data subsystem, including optional ETM decoding. The OpenCSD branch defines `HAVE_OPENCSD`, adds include paths, and links external libs when available and new enough.
- Risks: version probing is header-regex-based, so packaging quirks could break detection. `FORCE_ON` hard-fails if the library is missing or too old. The explicit minimum version guards against link/runtime failures from older distros missing required C API symbols.
- Study notes: the main nontrivial logic is the OpenCSD gating. Read that block as a compatibility firewall around `ETMTraceDecoder.cpp`; everything else is standard component-library aggregation.

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CMakeLists.txt`
- Purpose: builds `LLVMCoverage`, the coverage-mapping/profile-data subcomponent.
- Important symbols/configuration: sources are `CoverageMapping.cpp`, `CoverageMappingWriter.cpp`, and `CoverageMappingReader.cpp`; headers come from `llvm/ProfileData/Coverage`.
- Dependencies: links `Core`, `Object`, `ProfileData`, `Support`, and `TargetParser`, and depends on `intrinsics_gen`.
- Integration role: separates coverage mapping support from the broader `LLVMProfileData` library while depending on it for shared profile infrastructure.
- Risks: mostly build-level coupling; any API expansion in coverage code that reaches beyond listed components requires corresponding CMake updates.
- Study notes: this file is simple but clarifies layering: coverage support is a dedicated component on top of core profile-data facilities.
