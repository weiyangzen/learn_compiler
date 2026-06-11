## `sources/llvm-project/llvm/cmake/modules/AddLLVM.cmake`
- Purpose: central LLVM CMake orchestration layer for defining libraries, executables, tools, tests, docs-adjacent install targets, plugin/export behavior, PCH reuse, rpaths, codesigning, cross-tool helpers, and lit test target wiring.
- Important symbols/configuration: `llvm_add_library`, `add_llvm_executable`, `add_llvm_tool`, `add_unittest`, `add_lit_target`, `llvm_update_compile_flags`, `llvm_update_pch`, `add_llvm_symbol_exports`, `llvm_setup_rpath`, `llvm_externalize_debuginfo`, `llvm_codesign`, `process_llvm_pass_plugins`, plus many cache/global properties such as `LLVM_COMMON_DEPENDS`, `LLVM_LINK_COMPONENTS`, `LLVM_COMPONENT_LIBS`, `LLVM_EXPORTS`, `LLVM_LIT_*`.
- Dependencies/integration: includes `GNUInstallDirs`, `LLVMDistributionSupport`, `LLVMProcessSources`, `LLVM-Config`, `DetermineGCCCompatible`; calls many helper modules/functions assumed elsewhere (`llvm_map_components_to_libnames`, `llvm_config`, `get_target_export_arg`, `build_native_tool`, `llvm_install_library_symlink`, `LLVMInstallSymlink.cmake`). It is the hub other subprojects/macros build through.
- Risks/study notes: heavy reliance on mutable directory/global state means call order matters; behavior is platform-branch-heavy and ABI/toolchain-sensitive (export lists, sonames, linker detection, PCH reuse, plugin symbol export). Study target properties and global properties first; many later behaviors depend on earlier variables like `LLVM_ENABLE_LTO`, `LLVM_LINK_LLVM_DYLIB`, `BUILD_SHARED_LIBS`, `LLVM_ENABLE_PLUGINS`, `CMAKE_DISABLE_PRECOMPILE_HEADERS`.

## `sources/llvm-project/llvm/cmake/modules/AddOCaml.cmake`
- Purpose: defines `add_ocaml_library` for building LLVM OCaml bindings from `.ml/.mli` plus optional C stubs, documentation, install artifacts, and intermediate copy-to-build-area steps.
- Important symbols/configuration: arguments `OCAML`, `OCAMLDEP`, `C`, `CFLAGS`, `PKG`, `LLVM`, `NOCOPY`; target properties `OCAML_FLAGS`, `OCAML_ODOC`, `OCAML_OUTPUTS`; custom targets `ocaml_<name>`, `ocaml_all`, `ocaml_make_directory`.
- Dependencies/integration: assumes `FindOCaml` populated `OCAMLFIND`, `HAVE_OCAMLOPT`; uses `explicit_map_components_to_libraries`, LLVM include/library dirs, `get_subproject_title`; integrates with LLVM libs either via `-lLLVM` or explicit component/system libs and installs into `${LLVM_OCAML_INSTALL_PATH}` and `${LLVM_LIBRARY_DIR}/ocaml/llvm/`.
- Risks/study notes: command construction is string-heavy and path/rpath sensitive; `HAVE_OCAMLOPT` probe appears to invoke `ocamlc -version` twice rather than `ocamlopt`, so native-code capability detection is worth double-checking. The module excludes some build artifacts from install by extension filtering, so binding packaging behavior should be traced from `install_files`/`install_shlibs`.

## `sources/llvm-project/llvm/cmake/modules/AddSphinxTarget.cmake`
- Purpose: enables a top-level `sphinx` target and defines `add_sphinx_target` to build project docs with Sphinx builders like `html` and `man`.
- Important symbols/configuration: `LLVM_ENABLE_SPHINX`, `LLVM_BUILD_DOCS`, `SPHINX_WARNINGS_AS_ERRORS`, `LLVM_VERSION_SUFFIX`; generated target name `docs-<project>-<builder>`; build dirs `${builder}` and `_doctrees-<project>-<builder>`.
- Dependencies/integration: requires `FindSphinx`; uses `GNUInstallDirs`, `get_subproject_title`, `add_llvm_install_targets`; can inject environment variables via `ENV_VARS`.
- Risks/study notes: installation logic only handles `man` and `html`; other builders warn but are not installed. Clean-file bookkeeping is careful about doctree duplication, so doc targets are intended to be incremental-safe.

## `sources/llvm-project/llvm/cmake/modules/CMakeLists.txt`
- Purpose: generates LLVM package/export CMake files for both build tree and install tree, including `LLVMExports.cmake`, `LLVMBuildTreeOnlyTargets.cmake`, `LLVMConfig.cmake`, and `LLVMConfigVersion.cmake`.
- Important symbols/configuration: global properties `LLVM_EXPORTS`, `LLVM_EXPORTS_BUILDTREE_ONLY`, `LLVM_LIBS`; variables `LLVM_CONFIG_*`, `LLVM_EXPORTS_FILE`, `LLVM_BUILDTREEONLY_EXPORTS_FILE`; removes `intrinsics_gen`, `omp_gen`, `vt_gen` from `LLVM_COMMON_DEPENDS` for exported configs.
- Dependencies/integration: includes `ExtendPath`, `LLVMDistributionSupport`, `FindPrefixFromConfig`; relies on `get_config_exports_includes`, `install_distribution_exports`, `add_llvm_install_targets`. This is the packaging bridge between in-tree build metadata and downstream `find_package(LLVM)`.
- Risks/study notes: export generation depends on accurate global property population elsewhere, especially from `AddLLVM.cmake`. The explicit copy of nearby `.cmake` files into the build-tree package directory is compatibility glue and may hide stale-module issues if source/binary trees diverge.

## `sources/llvm-project/llvm/cmake/modules/CheckAtomic.cmake`
- Purpose: probes whether the host toolchain supports `std::atomic` and whether `libatomic` is required for normal and 64-bit atomics.
- Important symbols/configuration: helper functions `check_working_cxx_atomics`, `check_working_cxx_atomics64`; result vars `HAVE_CXX_ATOMICS_WITHOUT_LIB`, `HAVE_CXX_ATOMICS_WITH_LIB`, `HAVE_CXX_ATOMICS64_WITHOUT_LIB`, `HAVE_CXX_ATOMICS64_WITH_LIB`, `LLVM_ATOMIC_LIB`, `LLVM_HAS_ATOMICS`.
- Dependencies/integration: uses `CheckCXXSourceCompiles` and `CheckLibraryExists`; consults linker-detection vars like `LLVM_LINKER_IS_GNULD/GOLD/LLD/MOLD` to choose `--push-state,--as-needed` wrapping for `-latomic`.
- Risks/study notes: only GCC-compatible, XL, and MSVC branches are handled explicitly; other compilers fall through without setting all variables. `LLVM_HAS_ATOMICS` tests legacy builtin atomics separately from `std::atomic`, so thread-safety warnings may not exactly match modern C++ atomics capability.

## `sources/llvm-project/llvm/cmake/modules/CheckCompilerVersion.cmake`
- Purpose: enforces LLVM minimum and near-future “soft error” compiler/libstdc++ version policy at configure time.
- Important symbols/configuration: thresholds `GCC_MIN`, `CLANG_MIN`, `APPLECLANG_MIN`, `MSVC_MIN`, `LIBSTDCXX_MIN` and corresponding `*_SOFT_ERROR`; guard vars `LLVM_COMPILER_CHECKED`, `LLVM_FORCE_USE_OLD_TOOLCHAIN`, `LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN`.
- Dependencies/integration: uses `CheckCXXSourceCompiles`; integrates early into `HandleLLVMOptions.cmake`. Clang-on-non-libc++ additionally probes `_GLIBCXX_RELEASE` from headers; clang-cl checks simulated MSVC version.
- Risks/study notes: this file deliberately encodes project policy, not just technical capability. The MSVC 16.4 miscompile block is a hard configuration blocker unless explicitly overridden.

## `sources/llvm-project/llvm/cmake/modules/CheckProblematicConfigurations.cmake`
- Purpose: blocks or warns on known-bad build flag combinations, currently a focused policy gate.
- Important symbols/configuration: option `LLVM_ALLOW_PROBLEMATIC_CONFIGURATIONS`; macro `log_problematic`; current check scans MSVC C/C++ flags for `/arch:AVX...`.
- Dependencies/integration: intended to be included during option handling, before expensive build steps begin.
- Risks/study notes: scope is intentionally narrow. Because it pattern-matches raw flag strings, nonstandard spelling or generator-specific injection could evade the check.

## `sources/llvm-project/llvm/cmake/modules/CoverageReport.cmake`
- Purpose: adds coverage-report utility targets when LLVM is built with coverage instrumentation.
- Important symbols/configuration: gated by `LLVM_BUILD_INSTRUMENTED_COVERAGE`; finds `llvm-cov` and `llvm-profdata`; defines cache vars `LLVM_CODE_COVERAGE_TARGETS`, `LLVM_COVERAGE_SOURCE_DIRS`; custom targets `clear-profile-data` and `generate-coverage-report`.
- Dependencies/integration: uses `prepare-code-coverage-artifact.py`, target property `TYPE`, global property `LLVM_EXPORTS`, profile dir vars like `LLVM_PROFILE_DATA_DIR`; `generate-coverage-report` depends on `check-llvm`.
- Risks/study notes: target selection defaults to exported LLVM targets but only keeps shared libraries/executables. If `LLVM_CODE_COVERAGE_TARGETS` is explicitly set, the loop still appends `${COV_TARGETS}`, so behavior depends on whether `COV_TARGETS` is empty from earlier logic.

## `sources/llvm-project/llvm/cmake/modules/CrossCompile.cmake`
- Purpose: manages auxiliary native/cross build trees and native-tool bootstrapping used for cross-compilation or optimized host tools.
- Important symbols/configuration: `llvm_create_cross_target`, `get_native_tool_path`, `build_native_tool`; per-target cache vars `CROSS_TOOLCHAIN_FLAGS_<target>` and `CROSS_TOOLCHAIN_FLAGS_<project>_<target>`; custom targets `CREATE_*`, `CONFIGURE_*`.
- Dependencies/integration: includes `AddLLVM` and `LLVMExternalProjectUtils`; propagates many top-level LLVM settings into the secondary configure invocation, including projects/runtimes/targets/toolchain flags and optional external project source dirs.
- Risks/study notes: much of the design depends on path/string propagation into a separate configure step, so quoting and semicolon escaping are critical. Native-tool output paths are generator-dependent and hardcode `Release` for multi-config generators.

## `sources/llvm-project/llvm/cmake/modules/DetermineGCCCompatible.cmake`
- Purpose: sets a single feature flag describing whether the active compiler accepts GCC-style command-line flags.
- Important symbols/configuration: `LLVM_COMPILER_IS_GCC_COMPATIBLE` is set for GNU, Clang, and Intel; explicitly false for MSVC.
- Dependencies/integration: consumed broadly by option handling and compile/link flag assembly in other modules.
- Risks/study notes: small but foundational; if a new compiler ID is not covered, later modules may skip expected flag logic or treat the toolchain as unsupported.

## `sources/llvm-project/llvm/cmake/modules/FileLock.cmake`
- Purpose: standalone script-mode helper that serializes execution of a command behind a filesystem lock.
- Important symbols/configuration: input vars `LOCK_FILE_PATH` and `COMMAND`; `COMMAND` is split by replacing `@` with `;`.
- Dependencies/integration: uses `file(LOCK)` and `execute_process(COMMAND_ERROR_IS_FATAL ANY)`; suited for external-script invocation rather than normal function inclusion.
- Risks/study notes: `@` is the ad hoc argument separator, so commands containing literal `@` are awkward. Lock lifetime is just the lifetime of this CMake process.

## `sources/llvm-project/llvm/cmake/modules/FindDIASDK.cmake`
- Purpose: locates the Microsoft DIA SDK headers/libs and exposes an imported target for `diaguids`.
- Important symbols/configuration: `DIASDK_FOUND`, `DIASDK_INCLUDE_DIR`, `DIASDK_LIBRARIES`, `MSVC_DIA_SDK_DIR`, imported target `DIASDK::Diaguids`.
- Dependencies/integration: Windows-only; consults `LLVM_WINSYSROOT`, `VSINSTALLDIR`, `VSCMD_ARG_TGT_ARCH`, and `CMAKE_SIZEOF_VOID_P`; uses `find_package_handle_standard_args`.
- Risks/study notes: search is intentionally non-default-path and tied to Visual Studio-style layout. If environment variables are absent or architecture naming changes, discovery fails quietly except for a status warning.

## `sources/llvm-project/llvm/cmake/modules/FindFFI.cmake`
- Purpose: discovers libffi, verifies that `ffi_call` is linkable, and exports imported shared/static targets.
- Important symbols/configuration: `FFI_FOUND`, `FFI_INCLUDE_DIRS`, `FFI_LIBRARIES`, `FFI_STATIC_LIBRARIES`, `HAVE_FFI_CALL`, `FFI_HEADER`, `HAVE_FFI_H`, `HAVE_FFI_FFI_H`, imported targets `FFI::ffi` and `FFI::ffi_static`.
- Dependencies/integration: uses `PkgConfig`, `CMakePushCheckState`, `CheckCSourceCompiles` or `CheckCXXSourceCompiles`; respects user hints `FFI_REQUIRE_INCLUDE` and `FFI_LIBRARY_DIR`.
- Risks/study notes: success requires not just locating a library file but compiling/linking a tiny program against `ffi_call`, which is stronger than many find modules. Header-path detection supports either `ffi.h` or `ffi/ffi.h`, which downstream code must mirror via the cached `FFI_HEADER`.

## `sources/llvm-project/llvm/cmake/modules/FindLibEdit.cmake`
- Purpose: finds libedit and validates that the located header/library pair can actually compile `histedit.h`.
- Important symbols/configuration: `LibEdit_FOUND`, `LibEdit_INCLUDE_DIRS`, `LibEdit_LIBRARIES`, `LibEdit_VERSION_STRING`, `HAVE_HISTEDIT_H`, imported target `LibEdit::LibEdit`.
- Dependencies/integration: uses `PkgConfig`, `CheckIncludeFile`, `CMakePushCheckState`, `find_package_handle_standard_args`; version is parsed directly from header macros.
- Risks/study notes: it clears include/lib vars if the header probe fails, so presence on disk is not enough. Imported target is `INTERFACE IMPORTED`, so transitive link/include usage is straightforward for consumers.

## `sources/llvm-project/llvm/cmake/modules/FindLibXml2.cmake`
- Purpose: locates libxml2 shared and optionally static libraries, then exposes imported targets with pkg-config-derived compile flags.
- Important symbols/configuration: `LIBXML2_INCLUDE_DIR`, `LIBXML2_LIBRARY`, `LIBXML2_STATIC_LIBRARY`, `LibXml2_FOUND`, `LIBXML2_INCLUDE_DIRS`, `LIBXML2_LIBRARIES`, `LIBXML2_DEFINITIONS`, imported targets `LibXml2::LibXml2` and `LibXml2::LibXml2Static`.
- Dependencies/integration: prefers pkg-config hints from `libxml-2.0`; static target also attaches transitive static deps from `PC_LIBXML_STATIC_LIBRARIES`.
- Risks/study notes: if `LIBXML2_LIBRARIES` is preset, it is copied into `LIBXML2_LIBRARY` cache first, which affects override semantics. Static-link dependency reconstruction excludes only `xml2` itself, so downstream link correctness depends on pkg-config completeness.

## `sources/llvm-project/llvm/cmake/modules/FindLibpfm.cmake`
- Purpose: optional discovery/probing for `libpfm4` and one feature bit in its headers.
- Important symbols/configuration: gated by `LLVM_ENABLE_LIBPFM`; result vars `HAVE_LIBPFM`, `LIBPFM_HAS_FIELD_CYCLES`, plus intermediate header/library probe vars.
- Dependencies/integration: uses `CheckLibraryExists`, `CheckIncludeFile`, `CheckCXXSourceCompiles`; only enables support if the library and three perfmon headers are all present.
- Risks/study notes: the bitfield member probe for `perf_branch_entry.cycles` is a compile test because `CheckStructHasMember` cannot handle bitfields. Consumers should treat `HAVE_LIBPFM` and `LIBPFM_HAS_FIELD_CYCLES` as separate capability gates.

## `sources/llvm-project/llvm/cmake/modules/FindOCaml.cmake`
- Purpose: discovers `ocamlfind`, basic OCaml toolchain metadata, and provides a helper to query individual OCaml packages.
- Important symbols/configuration: `OCAMLFIND`, `OCAML_VERSION`, `OCAML_STDLIB_PATH`, `HAVE_OCAMLOPT`; function `find_ocamlfind_package(pkg [OPTIONAL] [VERSION ...])` sets `HAVE_OCAML_<PKG>` and `OCAML_<PKG>_VERSION`.
- Dependencies/integration: uses `FindPackageHandleStandardArgs`; `AddOCaml.cmake` assumes these variables/functions exist.
- Risks/study notes: `HAVE_OCAMLOPT` is set by running `ocamlc -version`, not `ocamlopt`, so the name is potentially misleading from the visible code. Package names are uppercased directly for variable emission, which matters for downstream spelling.

## `sources/llvm-project/llvm/cmake/modules/FindSphinx.cmake`
- Purpose: simple `find_package` module for Sphinx plus a few output-policy options.
- Important symbols/configuration: `SPHINX_EXECUTABLE`, `SPHINX_FOUND`, options `SPHINX_OUTPUT_HTML`, `SPHINX_OUTPUT_MAN`, `SPHINX_WARNINGS_AS_ERRORS`.
- Dependencies/integration: used by `AddSphinxTarget.cmake`; relies on `find_program` for `sphinx-build` or `sphinx-build2`.
- Risks/study notes: it does not validate Sphinx version or builder availability; the output options are declared here but builder creation is handled elsewhere.

## `sources/llvm-project/llvm/cmake/modules/FindZ3.cmake`
- Purpose: finds Z3 headers/libs and best-effort determines the Z3 version for version-aware configuration.
- Important symbols/configuration: `Z3_INCLUDE_DIR`, `Z3_LIBRARIES`, `Z3_VERSION_STRING`, `Z3_FOUND`; helper `check_z3_version` compiles/runs a tiny program calling `Z3_get_version`.
- Dependencies/integration: optionally searches `${LLVM_Z3_INSTALL_DIR}` first, then defaults; uses `find_package(Threads)` because Z3 may need thread libs; falls back to parsing `z3_version.h` when cross-compiling.
- Risks/study notes: version detection degrades to `"0.0.0"` on failure, intentionally making downstream version checks fail conservatively. The script performs both explicit-path and default-path searches without guarding against overwriting earlier finds, so later `find_path/find_library` behavior is worth understanding if custom install dirs are used.

## `sources/llvm-project/llvm/cmake/modules/Findzstd.cmake`
- Purpose: locates zstd headers and shared/static libraries and exposes whichever imported targets are valid on the platform.
- Important symbols/configuration: `zstd_INCLUDE_DIR`, `zstd_LIBRARY`, `zstd_STATIC_LIBRARY`, `zstd_FOUND`; imported targets `zstd::libzstd_shared` and `zstd::libzstd_static`; `zstd_STATIC_LIBRARY_SUFFIX` handles MSVC naming quirks.
- Dependencies/integration: uses `find_package_handle_standard_args`; on Windows/Cygwin it derives DLL location from import-lib location and install dir conventions.
- Risks/study notes: shared-vs-static classification is regex-based on filenames and explicitly excludes `.dll.a` from “static”. Consumers need to link the correct imported target because both may exist.

## `sources/llvm-project/llvm/cmake/modules/GenerateVersionFromVCS.cmake`
- Purpose: script-mode generator that writes preprocessor macros describing repository URL/revision into a header.
- Important symbols/configuration: inputs `NAMES`, `<NAME>_SOURCE_DIR`, `HEADER_FILE`; optional overrides `LLVM_FORCE_VC_REVISION`, `LLVM_FORCE_VC_REPOSITORY`, `<NAME>_VC_REPOSITORY`, `<NAME>_VC_REVISION`; emitted macros `<NAME>_REVISION` and `<NAME>_REPOSITORY`.
- Dependencies/integration: extends `CMAKE_MODULE_PATH` with its own directory and includes `VersionFromVCS`; calls `get_source_info(...)`; writes to `HEADER_FILE.tmp` then `copy_if_different`.
- Risks/study notes: state from one loop iteration is not explicitly cleared, so the fallback precedence should be read carefully if only one of revision/repository is forced. It is robust against unnecessary rebuild churn because the final header is only replaced on content changes.

## `sources/llvm-project/llvm/cmake/modules/GetErrcMessages.cmake`
- Purpose: captures host `std::error_code` message strings for a fixed set of POSIX-like error codes, for later use by lit configuration.
- Important symbols/configuration: function `get_errc_messages(outvar)`; tested errors are `ENOENT`, `EISDIR`, `EINVAL`, `EACCES`; outputs a semicolon-separated string.
- Dependencies/integration: uses `try_run`; cross-compilation without emulator returns empty output and emits a status message; comment explicitly ties ordering to `llvm/utils/lit/lit/llvm/config.py`.
- Risks/study notes: message text is locale/libstdc++/platform dependent by design, so this is host-observation logic rather than a stable constant map. Any consumer must preserve the documented order.

## `sources/llvm-project/llvm/cmake/modules/GetHostTriple.cmake`
- Purpose: computes the host target triple, using platform heuristics on Windows/AIX/zOS and `config.guess` elsewhere.
- Important symbols/configuration: function `get_host_triple(var)`; handles MSVC, clang-cl/MSVC simulation, MinGW, z/OS, AIX, generic Unix.
- Dependencies/integration: uses `CMAKE_C_COMPILER_ARCHITECTURE_ID`, `CMAKE_HOST_SYSTEM_PROCESSOR`, `CMAKE_SIZEOF_VOID_P`, and `${LLVM_MAIN_SRC_DIR}/cmake/config.guess`.
- Risks/study notes: Windows non-MSYS hosts outside the explicit branches only produce a warning and may leave the triple underdetermined. The non-Windows fallback depends on `sh` and executable `config.guess`.

## `sources/llvm-project/llvm/cmake/modules/GetLibraryName.cmake`
- Purpose: normalizes a library file path into a bare library name by stripping configured prefixes/suffixes.
- Important symbols/configuration: function `get_library_name(path name)`; uses `CMAKE_FIND_LIBRARY_PREFIXES` and `CMAKE_FIND_LIBRARY_SUFFIXES`.
- Dependencies/integration: generic helper for modules that need name recovery from file paths.
- Risks/study notes: behavior is only as good as the current CMake prefix/suffix lists; unusual filenames or empty entries are filtered but nonstandard platform naming may still surprise downstream consumers.

## `sources/llvm-project/llvm/cmake/modules/HandleLLVMOptions.cmake`
- Purpose: the main policy/configuration engine translating LLVM cache options into compile flags, linker flags, warning policy, sanitizer/LTO/PGO/PCH behavior, ABI toggles, platform quirks, and build-system job-pool settings.
- Important symbols/configuration: enormous surface area including `LLVM_ENABLE_LTO`, `LLVM_ENABLE_PIC`, `LLVM_ENABLE_WARNINGS`, `LLVM_ENABLE_WERROR`, `LLVM_USE_SANITIZER`, `LLVM_BUILD_INSTRUMENTED*`, `LLVM_ENABLE_EH`, `LLVM_ENABLE_RTTI`, `LLVM_EXPORT_SYMBOLS_FOR_PLUGINS`, `LLVM_ENABLE_IDE`, `LLVM_BUILD_INSTRUMENTED_COVERAGE`, `CMAKE_DISABLE_PRECOMPILE_HEADERS`, plus helper functions/macros `append`, `prepend`, `append_if`, `add_flag_if_supported`, `add_flag_or_print_warning`, `has_msvc_incremental_no_flag`, `get_compile_definitions`.
- Dependencies/integration: includes compiler/version/problematic-config modules, stdlib handling, flag-check helpers, source-processing utilities; feeds later logic in `AddLLVM.cmake` through globally mutated CMake flags and derived vars like `LINKER_IS_LLD`, `LLVM_HAVE_LINK_VERSION_SCRIPT`, `LLVM_PLUGIN_EXT`, `LLVM_DEFINITIONS`, `LLVM_SUPPORT_XCODE_SIGNPOSTS`, `HAVE_LLVM_LIBC`, `LLVM_ENABLE_ONDISK_CAS_default`.
- Risks/study notes: this file is highly stateful and order-sensitive; many options interact nontrivially, especially sanitizer + linker + platform combinations, assertions + ABI-breaking checks, PCH defaults, and relative-path remapping. For study, read in phases: toolchain detection, warning policy, platform/linker quirks, instrumentation/LTO, then PCH and optional subsystem toggles.

## `sources/llvm-project/llvm/cmake/modules/HandleLLVMStdlib.cmake`
- Purpose: applies user requests to use libc++ and/or statically link the C++ standard library.
- Important symbols/configuration: guard `LLVM_STDLIB_HANDLED`; option-driven flags `LLVM_ENABLE_LIBCXX`, `LLVM_STATIC_LINK_CXX_STDLIB`; probe results `CXX_COMPILER_SUPPORTS_STDLIB`, `CXX_LINKER_SUPPORTS_STDLIB`, `LLVM_LIBCXX_USED`.
- Dependencies/integration: includes `DetermineGCCCompatible`, `CheckCXXCompilerFlag`, `CheckLinkerFlag`; mutates `CMAKE_CXX_FLAGS` and linker flags early in configuration.
- Risks/study notes: only GCC-compatible compilers are explicitly supported; unsupported compilers just warn. Static stdlib linking is applied only to linker flags, not compile flags, which is correct but worth remembering when tracing effect.

## `sources/llvm-project/llvm/cmake/modules/LLVM-Build.cmake`
- Purpose: manages LLVM component metadata for `llvm-config`-style component queries and resolves component-library link dependencies.
- Important symbols/configuration: `LLVMBuildGenerateCFragment(OUTPUT ...)` emits a C array of `AvailableComponent` records; `LLVMBuildResolveComponentsLink()` materializes component-library links using `LLVM_LINK_COMPONENTS`, `LLVM_COMPONENT_NAME`, `LLVM_LIBTYPE`.
- Dependencies/integration: consumes global property `LLVM_COMPONENT_LIBS` and target/global properties populated by `add_llvm_component_library` / `add_llvm_component_group` in `AddLLVM.cmake`; calls `llvm_map_components_to_libnames`.
- Risks/study notes: component naming normalization strips `LLVM` prefixes and lowercases aggressively, matching `llvm-config` conventions. The special `Engine` augmentation depends on whether the native target advertises JIT support, so component closure is partly dynamic at configure time.
