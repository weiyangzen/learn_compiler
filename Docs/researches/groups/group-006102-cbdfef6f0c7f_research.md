## `sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.h`
- Purpose: declares libclang’s indexing bridge from Clang AST/index callbacks to stable C API structs (`CXIdx*`). `CXIndexDataConsumer` subclasses `index::IndexDataConsumer` and owns callback state, TU handle, scratch allocators, and client object maps.
- Important symbols/config: `ScratchAlloc` wraps `BumpPtrAllocator` lifetime via `StrAdapterCount`; `EntityInfo`, `ContainerInfo`, `DeclInfo` and specialized ObjC/C++ variants mirror libclang ABI payloads; `AttrListInfo` retains attribute arrays with manual intrusive refcounting; option gates include `CXIndexOpt_SuppressRedundantRefs`, `CXIndexOpt_IndexFunctionLocalSymbols`, and `CXIndexOpt_IndexImplicitTemplateInstantiations`.
- Dependencies/integration/risk: depends on Clang AST/Index internals, `CXCursor`, and `Index_Internal.h`; integrates directly with `Indexing.cpp` and client callbacks via `IndexerCallbacks`. Main risks are lifetime coupling to bump allocation, manual refcount correctness in `AttrListInfo`, and many declaration-specialized paths that must remain ABI-compatible with the public C structs.

## `sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.cpp`
- Purpose: implements deserialization of persistent/serialized diagnostics into libclang `CXDiagnosticSet` objects and exposes loaded-diagnostic behavior.
- Important symbols/config: `CXLoadedDiagnosticSetImpl` stores copied strings and virtual file entries in a bump allocator; `makeLocation` tags persistent locations by setting low bit of `ptr_data[0]`; `DiagLoader` subclasses `SerializedDiagnosticReader` and fills categories, warning flags, files, ranges, fix-its, and nested diagnostics.
- Dependencies/integration/risk: depends on serialized diagnostics reader, `CXFile`, `CXString`, and `clang_getRange`; integrates with `clang_loadDiagnostics`. Risk centers on the custom encoded-location ABI, trusting serialized IDs to map into `Files`, and bounded-but-still-manual string length checks (`>65536` treated as corruption).

## `sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.h`
- Purpose: declares `CXLoadedDiagnostic`, a `CXDiagnosticImpl` subclass representing diagnostics loaded from serialized files instead of live `StoredDiagnostic`s.
- Important symbols/config: stores `DiagLoc`, `Ranges`, `FixIts`, `Spelling`, `DiagOption`, `CategoryText`, `severity`, and `category`; `decodeLocation` is the key adapter for the tagged persistent-location representation.
- Dependencies/integration/risk: depends on `CIndexDiagnostic.h` and `llvm::StringRef`; consumed by `CXLoadedDiagnostic.cpp` and `CXSourceLocation.cpp`. Main study point is that this class is both diagnostic payload and part of source-location decoding ABI for loaded diagnostics.

## `sources/llvm-project/clang/tools/libclang/CXSourceLocation.cpp`
- Purpose: implements the C API for creating, comparing, decoding, and querying `CXSourceLocation`/`CXSourceRange`.
- Important symbols/config: `isASTUnitSourceLocation` distinguishes normal AST-backed locations from persistent loaded-diagnostic locations using bit tagging; `clang_getRange*` and the location query functions (`Expansion`, `Presumed`, `Spelling`, `File`) special-case loaded diagnostics; `clang_getLocation*` maps TU/file/line-offset input via `ASTUnit`.
- Dependencies/integration/risk: depends on `CXLoadedDiagnostic`, `CXFile`, `CXTranslationUnit`, `SourceManager`, and logging helpers; integrates with most libclang APIs that expose source coordinates. Risks are ABI fragility around raw pointer/bit encodings and assumptions that `ptr_data[0]` is a `SourceManager*` for AST-backed locations.

## `sources/llvm-project/clang/tools/libclang/CXSourceLocation.h`
- Purpose: declares inline translators between Clang `SourceLocation`/`SourceRange` and libclang `CXSourceLocation`/`CXSourceRange`.
- Important symbols/config: `translateSourceLocation` stores `SourceManager*`, `LangOptions*`, and raw encoding in the public C struct; `translateSourceRange` promises half-open external semantics; `translateCXRangeToCharRange` is declared for rewrite/edit consumers.
- Dependencies/integration/risk: depends on AST/source-location types and `clang-c/Index.h`; used by diagnostics, cursor, and rewrite code. Study note: this header defines the canonical in-memory contract for AST-backed locations, so any layout change is high ABI risk.

## `sources/llvm-project/clang/tools/libclang/CXStoredDiagnostic.cpp`
- Purpose: implements the live-diagnostic flavor of libclang’s diagnostic API by adapting `StoredDiagnostic`.
- Important symbols/config: severity mapping folds `Remark` into `CXDiagnostic_Warning`; `getDiagnosticOption` uses `DiagnosticIDs` and special-cases `fatal_too_many_errors` into `-ferror-limit=`; ranges and fix-its translate through `cxloc::translateSourceRange`.
- Dependencies/integration/risk: depends on `ASTUnit`, `DiagnosticIDs`, `CXSourceLocation`, and `CXString`; complements `CXLoadedDiagnostic` as the non-serialized path. Risk is mostly semantic stability: C API consumers see remapped severities/options that intentionally do not mirror every Clang internal distinction.

## `sources/llvm-project/clang/tools/libclang/CXString.cpp`
- Purpose: implements creation, pooling, and disposal of libclang `CXString` and `CXStringSet`.
- Important symbols/config: internal ownership flag enum distinguishes unmanaged, `malloc`-owned, and pooled-buffer strings; `createRef(StringRef)` deliberately duplicates non-empty `StringRef`s to avoid dangling backing storage; `CXStringPool` recycles `CXStringBuf` objects per translation unit.
- Dependencies/integration/risk: depends on `CXTranslationUnit` and `ASTUnit`; used pervasively across the C API. Key risk is ownership confusion at API boundaries; study the contract between `createRef`, `createDup`, pooled buffers, and `clang_disposeString`.

## `sources/llvm-project/clang/tools/libclang/CXString.h`
- Purpose: declares the internal libclang string helpers and pool abstractions.
- Important symbols/config: deleted `createRef(std::string)` prevents accidental references to temporary storage; `CXStringBuf` uses `SmallString<128>` and returns itself to a TU-owned pool on disposal; `getContents(const CXUnsavedFile&)` exposes unsaved-buffer data as `StringRef`.
- Dependencies/integration/risk: foundational header for string-returning APIs and unsaved-file ingestion. Risk is low-level API misuse: callers inside libclang must choose ref vs dup correctly to avoid leaks or dangling data.

## `sources/llvm-project/clang/tools/libclang/CXTranslationUnit.h`
- Purpose: defines the opaque libclang translation-unit implementation structs and helper accessors.
- Important symbols/config: `CXTranslationUnitImpl` aggregates `CIndexer`, `ASTUnit`, `CXStringPool`, diagnostics, overridden cursor pool, comment XML converter, parsing options, and original arguments; `cxtu::MakeCXTranslationUnit`, `getASTUnit`, `isASTReadError`, and `CXTUOwner` manage lifetime and validity.
- Dependencies/integration/risk: central shared state for most libclang subsystems. Risk is structural ABI fragility inside the library and many void-pointer side stores (`Diagnostics`, `OverridenCursorsPool`) that require matched implementation knowledge elsewhere.

## `sources/llvm-project/clang/tools/libclang/CXType.cpp`
- Purpose: implements the large libclang type-introspection surface, converting Clang `QualType` and declaration/type AST state into stable `CXType`/type-query APIs.
- Important symbols/config: `MakeCXType` normalizes attributed, BTF-tagged, paren, ObjC special, and decayed types depending on `CXTranslationUnit_IncludeAttributedTypes`; many query APIs expose declaration types, canonical/pointee/result/element/template/objective-C types, layout info, calling conventions, exception specs, and encodings.
- Dependencies/integration/risk: depends heavily on AST type system, cursor helpers, `ASTContext`, and printing. Risks are semantic drift and edge-case coverage: many APIs return sentinel invalid/error codes for incomplete, dependent, deduced, or unsupported types, and several comments note intentionally imperfect behavior (`clang_getAddressSpace`, EST exposure).

## `sources/llvm-project/clang/tools/libclang/CXType.h`
- Purpose: declares the internal constructor `cxtype::MakeCXType`.
- Important symbols/config: minimal header, but this function is the canonical packing step from `QualType` plus TU to public `CXType`.
- Dependencies/integration/risk: used throughout type/cursor code; any change affects every type-returning API. Study note: the real semantics live in `CXType.cpp`, especially around normalization and TU-coupled payload storage.

## `sources/llvm-project/clang/tools/libclang/CursorVisitor.h`
- Purpose: declares libclang’s AST cursor traversal engine, including declaration/type visitors and an explicit worklist for statement recursion.
- Important symbols/config: `VisitorJob` encodes deferred traversal work kinds; `CursorVisitor` stores TU, ASTUnit, parent/statement-parent cursors, client visitor callbacks, region-of-interest filtering, preprocessor visitation policy, and cached worklists; many `Visit*` overloads cover Clang declaration, type-location, template, and concepts nodes.
- Dependencies/integration/risk: depends on `CXCursor`, `CXTranslationUnit`, `Index_Internal.h`, AST visitors, and optional concepts support; this is the core of `clang_visitChildren`-style APIs. Risks are traversal completeness, parent-state correctness via `SetParentRAII`, and complexity around ROI filtering and mixed AST/preprocessor visitation.

## `sources/llvm-project/clang/tools/libclang/FatalErrorHandler.cpp`
- Purpose: exposes C API helpers to install/uninstall an LLVM fatal error handler that prints a libclang-specific fatal message and aborts.
- Important symbols/config: `aborting_fatal_error_handler` writes directly to `stderr` instead of LLVM streams to avoid recursion; public extern "C" entry points replace/remove the global LLVM fatal handler.
- Dependencies/integration/risk: depends on LLVM error-handling globals; integration is process-wide, not TU-scoped. Risk is global side effects for embedders sharing LLVM with other components.

## `sources/llvm-project/clang/tools/libclang/Index_Internal.h`
- Purpose: provides small internal compatibility helpers for libclang indexing and block-based visitor APIs.
- Important symbols/config: `INVOKE_BLOCK2` abstracts native blocks vs manual block structs; fallback defines `CXCursorAndRangeVisitorBlock`; `RangeComparisonResult` is shared by cursor visitation/ROI logic.
- Dependencies/integration/risk: supports Objective-C blocks and non-block compilers without changing external API. Main risk is platform/compiler-conditional behavior around blocks ABI.

## `sources/llvm-project/clang/tools/libclang/Indexing.cpp`
- Purpose: implements libclang’s source-file and translation-unit indexing entry points, including frontend setup, preprocessing hooks, skip-parsed-bodies optimization, and callback plumbing.
- Important symbols/config: `PPRegion`, `ThreadSafeParsedRegions`, and `ParsedSrcLocationsTracker` implement cross-action body-skipping keyed by preprocessor regions; `IndexPPCallbacks` forwards includes/main-file entry to `CXIndexDataConsumer`; `IndexingFrontendAction` builds a multiplex consumer combining the custom data consumer with Clang’s indexing AST consumer; `clang_indexSourceFile_Impl` and `clang_indexTranslationUnit_Impl` assemble diagnostics, invocation, unsaved files, TU options, crash recovery, and output TU ownership.
- Dependencies/integration/risk: sits at the center of libclang indexing, depending on ASTUnit, compiler invocation/frontend, preprocessor records, crash recovery, and `CXIndexDataConsumer`. Risks include subtle concurrency/state behavior in skip-body caching, many option interactions (`DetailedRecord`, preamble, diagnostics, modules), and heavy reliance on crash-recovery cleanup correctness.

## `sources/llvm-project/clang/tools/libclang/Obsolete.cpp`
- Purpose: preserves removed ARCMigrate-era C API symbols for ABI compatibility while making them fail loudly.
- Important symbols/config: each obsolete remapping function prints a fixed error to `llvm::errs()` and returns null/zero/no-op.
- Dependencies/integration/risk: integration role is purely symbol retention for existing binaries. Risk is low technically but important ABI-wise: removing these stubs would break older clients.

## `sources/llvm-project/clang/tools/libclang/Rewrite.cpp`
- Purpose: implements the libclang rewriter C API on top of `clang::Rewriter`.
- Important symbols/config: `clang_CXRewriter_create` validates TU and constructs `Rewriter` from the TU source manager/lang opts; edit operations translate `CXSourceLocation`/`CXSourceRange` back to Clang source constructs via `cxloc`.
- Dependencies/integration/risk: depends on `CXSourceLocation`, `CXTranslationUnit`, and `Rewrite/Core/Rewriter`; exported via `libclang.map`. Risk is that rewrite correctness depends on source-range semantics defined in `CXSourceLocation.h`, especially half-open range translation.

## `sources/llvm-project/clang/tools/libclang/libclang.map`
- Purpose: version script/export manifest for libclang shared-library symbols.
- Important symbols/config: groups exports by LLVM version blocks (`LLVM_13`, `LLVM_16`, `LLVM_17`, `LLVM_19`, `LLVM_20`, `LLVM_21`, `LLVM_23`); marks everything else `local: *;`.
- Dependencies/integration/risk: this file is ABI-critical for shared-library symbol visibility and symbol-version evolution; new public APIs must be placed in the correct block. Study note: it is the best single source here for understanding which APIs are public and when they were introduced.

## `sources/llvm-project/clang/tools/libclang/linker-script-to-export-list.py`
- Purpose: converts the linker version script into a plain export list for platforms that do not use linker version scripts.
- Important symbols/config: regex extracts indented `clang_*` identifiers up to `;` and writes one symbol per line.
- Dependencies/integration/risk: build-tooling helper tied to `libclang.map` formatting conventions. Risk is brittleness: it ignores non-`clang_` exports and assumes current indentation/syntax shape.

## `sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByHIP.cpp`
- Purpose: implements AMD GPU architecture detection through dynamically loaded HIP runtime APIs for the `offload-arch` tool.
- Important symbols/config: defines version-specific `hipDeviceProp_tR0600` and `R0000` layout shims to read `gcnArchName`; CLI option `--hip-api-version` can force `auto`, `r0600`, `r0000`, or `unversioned`; Windows-only search logic prefers highest-version `amdhip64_*.dll` and primes dependency resolution with `LoadLibraryExW`.
- Dependencies/integration/risk: depends on LLVM support libraries, dynamic loading, and platform APIs; invoked from `OffloadArch.cpp`. Largest risk is binary-layout coupling to HIP runtime struct layouts and symbol names across versions, especially since the code intentionally reimplements ABI slices instead of including HIP headers.

## `sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByKFD.cpp`
- Purpose: detects AMD GPUs on Linux by reading KFD sysfs topology instead of HIP.
- Important symbols/config: scans `/sys/devices/virtual/kfd/kfd/topology/nodes`, parses per-node `properties`, extracts `gfx_target_version`, and prints `gfx<major><minor><step>` names in node order.
- Dependencies/integration/risk: depends only on filesystem/path/memory-buffer helpers; used as the preferred AMD path on non-Windows before HIP fallback. Risk is environmental fragility: hard-coded sysfs layout, no ROCm visibility filtering, and strict parse failure behavior.

## `sources/llvm-project/clang/tools/offload-arch/CMakeLists.txt`
- Purpose: builds the `offload-arch` tool and installs legacy symlink names.
- Important symbols/config: links LLVM `Support` and `clangBasic`; sources are `OffloadArch.cpp`, `NVPTXArch.cpp`, `AMDGPUArchByKFD.cpp`, `AMDGPUArchByHIP.cpp`, `LevelZeroArch.cpp`; creates symlinks `amdgpu-arch` and `nvptx-arch`.
- Dependencies/integration/risk: build-system glue defining tool composition and legacy binary compatibility. Study note: the symlinks explain the `argv[0]`-based vendor override logic in `OffloadArch.cpp`.

## `sources/llvm-project/clang/tools/offload-arch/LevelZeroArch.cpp`
- Purpose: implements Intel GPU detection via dynamically loaded Level Zero APIs.
- Important symbols/config: locally redeclares enough Level Zero types/constants/functions to avoid SDK dependency; wrapper macros store symbol pointers and convert calls to error-checked wrappers; `printGPUsByLevelZero` enumerates GPU drivers/devices and prints `DeviceProperties.name`.
- Dependencies/integration/risk: depends on `libze_loader.so` and LLVM dynamic loading; called from `OffloadArch.cpp`. Risk is ABI drift from manually mirrored Level Zero declarations and failure if required symbols are absent or changed.

## `sources/llvm-project/clang/tools/offload-arch/NVPTXArch.cpp`
- Purpose: implements NVIDIA GPU architecture detection through the CUDA driver API.
- Important symbols/config: dynamically loads `libcuda.so.1` and resolves `cuInit`, `cuDeviceGetCount`, `cuGetErrorString`, `cuDeviceGet`, and `cuDeviceGetAttribute`; prints `sm_<major><minor>` for each detected device.
- Dependencies/integration/risk: depends on CUDA driver presence but not compile-time CUDA headers; integrated as the NVIDIA vendor backend. Main risk is the hand-declared subset of CUDA enums/function signatures and Linux-specific shared-object name.

## `sources/llvm-project/clang/tools/offload-arch/OffloadArch.cpp`
- Purpose: top-level CLI for enumerating offloading device architectures across AMD, NVIDIA, and Intel backends.
- Important symbols/config: options `-h`, `--only`, and `--verbose`; vendor dispatch table maps to AMD/KFD-or-HIP, CUDA, and Level Zero backends; legacy executable names `amdgpu-arch` and `nvptx-arch` override `--only`.
- Dependencies/integration/risk: central integrator for the offload-arch tool. Risk is intentionally simple aggregation semantics: it returns bitwise-AND of backend statuses, so mixed-vendor failures can collapse into a generic nonzero result with limited source attribution unless `--verbose` is used.

## `sources/llvm-project/clang/tools/scan-build-py/CMakeLists.txt`
- Purpose: installs and stages the Python-based `scan-build` toolset, support libraries, resources, and the dynamically built `libear` sources.
- Important symbols/config: `CLANG_INSTALL_SCANBUILDPY` gate; `scan-build` is renamed to `scan-build-py` on install to avoid clashing with the Perl version; custom commands copy scripts/resources into build-tree `bin`, `libexec`, `lib/libscanbuild`, and `lib/libear`.
- Dependencies/integration/risk: build-system packaging for the Python static analyzer tooling. Risk is mostly maintenance: lists are manual inventories, so missing a file here silently breaks packaging/install behavior.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libear/__init__.py`
- Purpose: Python-side build helper for the interception shared library `libear`.
- Important symbols/config: `build_libear` configures feature probes, writes `config.h`, and builds a release shared library; `Toolset`/`DarwinToolset`/`UnixToolset`/`LinuxToolset` abstract platform-specific flags and naming; `Configure` compiles probe snippets for exec/spawn symbols and `_NSGetEnviron`.
- Dependencies/integration/risk: depends on a working C compiler, temp directories, subprocess execution, and the local `ear.c`/`config.h.in`; used by scan-build’s interception flow. Risk is portability and failure opacity: Windows is unsupported, detection is compile-and-link based, and exceptions degrade to `None` with only logged detail.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libear/config.h.in`
- Purpose: template for the generated `config.h` used when compiling `ear.c`.
- Important symbols/config: `#cmakedefine` entries track availability of various `exec*`, `posix_spawn*`, `_NSGetEnviron`, and `APPLE`.
- Dependencies/integration/risk: consumed by the Python `Configure.write_by_template` flow, not CMake proper despite `#cmakedefine` syntax. Study note: this file defines the feature matrix that controls which interposed functions are actually compiled in `ear.c`.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libear/ear.c`
- Purpose: shared-library interposer that logs process-creation calls by overriding `exec*` and `posix_spawn*` functions via dynamic linker preload mechanisms.
- Important symbols/config: uses generated `config.h` to compile only supported hooks; captures/restores `INTERCEPT_BUILD_TARGET_DIR` and preload-related env vars (`LD_PRELOAD` or `DYLD_INSERT_LIBRARIES` plus Darwin flat-namespace flag); `bear_report_call` appends records to per-process `.cmd` files using control-character separators; `DLSYM` resolves the next real libc symbol via `RTLD_NEXT`.
- Dependencies/integration/risk: integrates with scan-build interception via environment injection and the generated `libear` binary. Risks are significant: interposition is process-global, heavily environment-dependent, uses `exit(EXIT_FAILURE)` on many internal errors, and must carefully avoid infinite recursion or corrupting child-process environments.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/__init__.py`
- Purpose: common Python utilities for scan-build command wrappers, logging, subprocess execution, interception environment setup, and duplicate filtering.
- Important symbols/config: `Execution` and `CtuConfig` namedtuples define common data shapes; `command_entry_point` standardizes logging/error-to-exit-code behavior; `compiler_wrapper` executes the real compiler based on JSON stored in `INTERCEPT_BUILD` and then runs post-processing; `wrapper_environment` builds that JSON payload.
- Dependencies/integration/risk: depends on stdlib modules only and underpins multiple higher-level scan-build scripts. Main risk is wrapper robustness: it relies on environment-encoded compiler commands and regex-based C++ wrapper name detection, so packaging or wrapper naming mistakes can break interception behavior.
