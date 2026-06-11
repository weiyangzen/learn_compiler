## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VectorCombine.cpp`
Purpose: function-local vector IR combine pass that rewrites scalar/vector boundary patterns using `TargetTransformInfo` cost modeling. It handles both “early folds only” cleanup and later, more codegen-oriented vector reshaping.

Important symbols/configuration:
- `VectorCombine` owns `IRBuilder`, `TTI`, `DominatorTree`, `AAResults`, `DataLayout`, `SimplifyQuery`, an `InstructionWorklist`, and `NextInst` for safe deletion during iteration.
- Command-line controls: `disable-vector-combine`, `disable-binop-extract-shuffle`, `vector-combine-max-scan-instrs`.
- Statistics track formed vector/scalar operations (`NumVecLoad`, `NumVecCmp`, `NumScalarOps`, etc.).
- `replaceValue`/`eraseInstruction` are the core mutation helpers; they preserve worklist progress and aggressively clean dead instructions.

Dependencies:
- Heavy use of LLVM analysis and IR utilities: `TargetTransformInfo`, `ValueTracking`, `VectorUtils`, `Loads`, `Local`, `LoopUtils`, `PatternMatch`, alias analysis, dominance, assumption cache.
- Cost decisions are almost always driven by `TTI` APIs (`getMemoryOpCost`, `getShuffleCost`, `getArithmeticInstrCost`, reduction/minmax/cast costs).

Integration role:
- `run()` scans each reachable basic block, dispatches by opcode/type, then drains a worklist for newly exposed folds.
- `VectorCombinePass::run` is a function pass wrapper that requests `AssumptionAnalysis`, `TargetIRAnalysis`, `DominatorTreeAnalysis`, and `AAManager`, and preserves CFG analyses after mutation.

Visible transform families:
- Load formation/scalarization: `vectorizeLoadInsert`, `widenSubvectorLoad`, `scalarizeLoad*`, `foldSingleElementStore`, `shrinkLoadForShuffles`.
- Extract/insert/shuffle/cast rewrites: `foldExtractExtract`, `foldInsExt*`, `foldBitcastShuffle`, `foldShuffleOf*`, `foldShuffleToIdentity`, `shrinkPhiOfShuffles`, `shrinkType`.
- Reduction-focused folds: `foldBinopOfReductions`, `foldShuffleFromReductions`, `foldShuffleChainsToReduce`, `foldCastFromReductions`, and several compare simplifications around `vector_reduce_*`.
- VP/scalarization: `scalarizeVPIntrinsic`, `scalarizeOpOrCmp`, `scalarizeExtExtract`.

Risks:
- Correctness is tightly coupled to poison/UB reasoning; many folds explicitly reject div/rem, non-speculatable ops, scalable vectors, or require `freeze`.
- Profitability is target-sensitive; bad `TTI` answers can produce worse IR even when legality checks pass.
- Several transforms depend on bounded local scanning (`MaxInstrsToScan`) or same-block assumptions, so behavior is intentionally conservative.
- Deletion/worklist logic is intricate; `NextInst` and recursive dead-instruction cleanup are essential to iterator safety.

Study notes:
- Start from `run()` to understand dispatch order and early-vs-late fold policy.
- Then read helper legality/cost pieces: `canWidenLoad`, `isExtractExtractCheap`, `ScalarizationResult`, `canScalarizeAccess`, `computeAlignmentAfterScalarization`.
- The file is mostly a library of pattern-specific, cost-gated rewrites rather than one unified vectorization algorithm.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/Vectorize.cpp`
Purpose: tiny library-level initialization hook for vectorization-related passes linked into `libLLVMVectorizeOpts`.

Important symbols/configuration:
- `llvm::initializeVectorization(PassRegistry &Registry)` currently initializes only `LoadStoreVectorizerLegacyPass`.

Dependencies:
- `llvm/InitializePasses.h` and `llvm/PassRegistry.h`.

Integration role:
- Central place for legacy pass registration when this library is linked.
- The file comment claims common infrastructure/C bindings support, but the visible code here is only pass initialization.

Risks:
- Easy maintenance trap: adding new passes to the vectorization library but forgetting to register them here.
- Only legacy-pass registration is visible; new-pass-manager setup is elsewhere.

Study notes:
- This file is intentionally minimal; treat it as registration glue, not transformation logic.

## `sources/llvm-project/llvm/lib/WindowsDriver/CMakeLists.txt`
Purpose: declares the `LLVMWindowsDriver` component library build.

Important symbols/configuration:
- Builds `LLVMWindowsDriver` from `MSVCPaths.cpp`.
- Exposes headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/WindowsDriver`.
- Links optional external `${imported_libs}` plus LLVM components `Option`, `Support`, and `TargetParser`.

Dependencies:
- Depends on CMake-side population of `${imported_libs}` from outside this file.

Integration role:
- Defines the build boundary for Windows toolchain path-discovery support used by LLVM code that needs MSVC/SDK probing.

Risks:
- `${imported_libs}` is implicit here; misconfiguration upstream could silently alter link behavior.
- Only one translation unit is listed, so most library behavior is concentrated in `MSVCPaths.cpp`.

Study notes:
- Useful as a quick map of public header root and link-time dependencies for the Windows driver support library.

## `sources/llvm-project/llvm/lib/WindowsDriver/MSVCPaths.cpp`
Purpose: Windows-specific path-discovery helpers for MSVC toolchains, Windows SDKs, and UCRT locations, with multiple discovery strategies and layout abstractions.

Important symbols/configuration:
- Directory/version helpers: `getHighestNumericTupleInDirectory`, `getWindows10SDKVersionFromPath`, `getWindowsSDKDirViaCommandLine`.
- Registry helpers: `readFullStringValue` and `getSystemRegistryString` support direct lookups plus `$VERSION` highest-version key expansion.
- Architecture mapping helpers: `archToWindowsSDKArch`, `archToLegacyVCArch`, `archToDevDivInternalArch`.
- Path composition/layout APIs: `appendArchToWindowsSDKLibPath`, `getSubDirectoryPath`, `useUniversalCRT`.
- Discovery entry points: `getWindowsSDKDir`, `getUniversalCRTSdkDir`, `findVCToolChainViaCommandLine`, `findVCToolChainViaEnvironment`, `findVCToolChainViaSetupConfig`, `findVCToolChainViaRegistry`.
- `ToolsetLayout` and `SubDirectoryType` drive path layout branching.

Dependencies:
- LLVM support libraries for paths, process env, programs, VFS, version parsing, host triple handling.
- Windows-only branches use Win32 registry APIs and, under `_MSC_VER`, COM Setup Configuration APIs (`MSVCSetupApi.h`, `ISetupConfiguration*`).

Integration role:
- Encapsulates all visible MSVC/SDK probing logic behind reusable functions rather than scattering it across drivers.
- Supports explicit command-line overrides first, then environment, Setup Config COM, and registry fallbacks.

Risks:
- Behavior is platform/compiler gated: large portions are no-ops outside `_WIN32` or `_MSC_VER`.
- Several code paths intentionally “trust the user” and skip validation for command-line/sysroot overrides.
- Registry parsing uses version-string heuristics and fixed-size local buffers; it is conservative but old-style code worth auditing.
- `findVCToolChainViaEnvironment` infers toolchain layout from `PATH` patterns and executable presence, which is heuristic and can mis-detect non-MSVC `cl.exe`/`link.exe` environments.

Study notes:
- Read discovery in priority order: command line/sysroot -> env -> Setup Config -> registry.
- `getSubDirectoryPath` is the main layout-normalization function; it explains how LLVM abstracts Older VS, VS2017+, and DevDiv internal trees.
- The code is mostly about robust path inference, not compiler invocation.

## `sources/llvm-project/llvm/lib/WindowsManifest/CMakeLists.txt`
Purpose: declares the `LLVMWindowsManifest` component library and its optional `libxml2` integration.

Important symbols/configuration:
- Includes `GetLibraryName`.
- Chooses `LibXml2::LibXml2Static` vs `LibXml2::LibXml2` based on `LLVM_USE_STATIC_LIBXML2` when `LLVM_ENABLE_LIBXML2` is on.
- Builds `LLVMWindowsManifest` from `WindowsManifestMerger.cpp`.
- Header roots include `${LLVM_MAIN_INCLUDE_DIR}/llvm/WindowsManifest` and `${Backtrace_INCLUDE_DIRS}`.
- Links LLVM `Support` plus optional `${imported_libs}`.
- Extra `llvm-config` compatibility block computes the concrete libxml2 library path and stores it in target property `LLVM_SYSTEM_LIBS`.

Dependencies:
- Optional dependency on libxml2 and the `GetLibraryName` CMake helper.
- Uses target property inspection to bridge CMake targets into `llvm-config` metadata.

Integration role:
- Build-system glue for Windows manifest support, with explicit handling for static vs shared libxml2 and downstream `llvm-config` consumers.

Risks:
- The post-build `llvm-config` block is transitional and configuration-sensitive (`LOCATION_${build_type}` vs `LOCATION`).
- Behavior changes materially when `LLVM_ENABLE_LIBXML2` is off: imported libs and system lib propagation disappear.

Study notes:
- This file is mostly about packaging/link metadata rather than manifest logic.
- The most important detail is the compatibility bridge for `llvm-config`; that is the only nontrivial logic shown here.
