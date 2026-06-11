## `sources/mold/third-party/tbb/.github/workflows/codeql.yml`
Runs GitHub CodeQL on `master` pushes, PRs to `master`, and a weekly Monday schedule for both `cpp` and `python`. Key pieces are `step-security/harden-runner`, `actions/checkout`, `github/codeql-action/init`, `autobuild`, and `analyze`, with `security-events: write` for SARIF upload. Integration role is repository security scanning only; main risk is reliance on `autobuild`, which can miss nonstandard native build steps.

## `sources/mold/third-party/tbb/.github/workflows/coverity.yml`
Push-only `master` workflow for Coverity Scan, additionally gated to the upstream repo name `uxlfoundation/oneTBB`. It downloads the Coverity tool with `COVERITY_TOKEN`, configures CMake with `-DTBB_CPF=ON`, builds via `cov-build`, archives `cov-int`, and submits results with `COVERITY_EMAIL`. Risk points are secret dependence, external `curl` downloads, and a fixed Linux/GCC build path that may not match all supported configurations.

## `sources/mold/third-party/tbb/.github/workflows/issue_labeler.yml`
Auto-labels issues and PRs on `opened` and `edited` events using `github/issue-labeler@v3.4` and repo-local config `.github/issue_labeler.yml`. Permissions are limited to writing issues and pull requests. Study note: `enable-versioned-regex: 0` disables versioned regex handling, and the inline comment explicitly notes the action may not be current.

## `sources/mold/third-party/tbb/.github/workflows/labeler.yml`
Applies labels on `pull_request_target` using `actions/labeler@v5` and `.github/labeler.yml`. It checks out the repository before running the labeler and only needs PR write plus content read permissions. Main risk is the generally sensitive `pull_request_target` event model, though this workflow only performs labeling.

## `sources/mold/third-party/tbb/.github/workflows/ossf-scorecard.yml`
Runs OSSF Scorecard on branch protection events, daily schedule, and `master` pushes. It checks out with `persist-credentials: false`, runs `ossf/scorecard-action` to produce `results.sarif`, and enables `publish_results: true`; artifact and SARIF upload steps are present but commented out. Integration role is supply-chain posture tracking; risk is that GitHub code-scanning upload is currently disabled despite `security-events: write`.

## `sources/mold/third-party/tbb/BUILD.bazel`
Community-maintained Bazel build defining `cc_library` targets for `tbb`, `tbbmalloc`, and `tbbmalloc_proxy`, plus a small set of `cc_test`s. Important configuration includes platform `select()` logic for headers, `-mwaitpkg`, pthread/dl/rt link flags, `__TBB_BUILD`/`__TBBMALLOC_BUILD`, and x86_64-only ITT tooling sources. Study note: maintainers explicitly disclaim internal Bazel use, so this file is an integration layer with higher drift/security risk than the CMake build.

## `sources/mold/third-party/tbb/CMakeLists.txt`
Primary build orchestrator for oneTBB: sets policies, extracts version/interface/binary numbers from `include/oneapi/tbb/version.h`, defines most build options, chooses output directory naming, finds `Threads`, loads every `cmake/*.cmake`, includes compiler-specific settings, and adds subdirectories for `src`, `test`, `examples`, `benchmark`, Android helpers, Python bindings, and install packaging. Important knobs include `TBB_TEST`, `TBB_BUILD`, `TBBMALLOC_BUILD`, `TBB_ENABLE_IPO`, `TBB_CONTROL_FLOW_GUARD`, `TBB_FILE_TRIM`, `BUILD_SHARED_LIBS`, and `TBB_FIND_PACKAGE`. Risks are high complexity, lots of global state, `file(GLOB)`-based inclusion, and explicit warning that static-library mode is unsupported.

## `sources/mold/third-party/tbb/MODULE.bazel`
Minimal Bzlmod metadata declaring module `onetbb` with compatibility level `1` and a dependency on `platforms` `0.0.10`. Its role is Bazel module-system integration, not build logic. Risk is mostly staleness because it exposes very little behavior by itself.

## `sources/mold/third-party/tbb/WORKSPACE.bazel`
Legacy Bazel workspace marker with no repository rules or dependencies. It exists so non-Bzlmod Bazel can treat the tree as a workspace. Study note: the file is intentionally skeletal and carries the same “community-based” disclaimer as the Bazel build.

## `sources/mold/third-party/tbb/cmake/android/device_environment_cleanup.cmake`
Android helper script that imports `environment.cmake` and removes `${ANDROID_DEVICE_TESTING_DIRECTORY}` from the device. It is a cleanup hook for Android test runs. Main risk is the destructive `rm -rf` on a computed path.

## `sources/mold/third-party/tbb/cmake/android/environment.cmake`
Defines shared Android-device helpers: fixed device test directory, `adb` discovery, `execute_on_device(cmd)`, and `transfer_data(data_path)`. It is the base dependency for Android launch and cleanup scripts. Risk is shell/path fragility because commands are passed as single strings to `adb shell`, and configuration hard-fails if `adb` is absent.

## `sources/mold/third-party/tbb/cmake/android/test_launcher.cmake`
Pushes test binaries and shared libraries to the Android device, chmods the staging directory, and executes the test with `LD_LIBRARY_PATH` set to that directory. It depends on `BINARIES_PATH` and `TEST_NAME` being set by the caller and uses the macros from `environment.cmake`. Risk is limited observability and brittle glob-based deployment of all `.so*` files.

## `sources/mold/third-party/tbb/cmake/compilers/AppleClang.cmake`
AppleClang-specific compile/link policy: exported-symbol list naming, warning levels, `_XOPEN_SOURCE`, optional depfile flag, conditional removal of `-Werror`, x86_64 `-mrtm`/`-mwaitpkg`, file-prefix trimming, and `tbbmalloc` no-rtti/no-exceptions flags. It plugs into the root CMake compiler-selection path. Risk comes from version- and architecture-gated flags that may drift with Apple toolchains.

## `sources/mold/third-party/tbb/cmake/compilers/Clang.cmake`
General Clang profile covering Emscripten, Apple, Windows-via-`MSVC.cmake`, and ELF platforms. Important outputs are symbol export style, warning policy, hardening flags (`-Wformat-security`, stack protector, RELRO/NOW, `_FORTIFY_SOURCE`), x86 ISA flags, and IPO flags. Study note: it is a base profile reused by `IntelLLVM.cmake`, so changes here affect more than plain Clang builds.

## `sources/mold/third-party/tbb/cmake/compilers/GNU.cmake`
GCC-oriented compiler settings with ELF/Mach-O export handling, warning policy, assembler-version probing, x86 waitpkg/RTM flags, security hardening, MIPS test workarounds, LTO, and `-fopenmp`. The standout symbol is injected macro `__TBB_GNU_ASM_VERSION`, computed by parsing `gcc -Wa,-v` output. Risk is brittle environment parsing plus aggressive low-level flags that assume relatively modern binutils and CPUs.

## `sources/mold/third-party/tbb/cmake/compilers/Intel.cmake`
Adapts settings for classic Intel compilers by delegating to `MSVC.cmake`, `AppleClang.cmake`, or `GNU.cmake` and then layering Intel-specific OpenMP and IPO flags. Non-Apple/non-MSVC builds also add `-static-intel` and 32-bit stack alignment handling. Integration role is a thin policy overlay; the main study point is how much it inherits from the delegated profile.

## `sources/mold/third-party/tbb/cmake/compilers/IntelLLVM.cmake`
Compiler profile for Intel’s LLVM-based toolchain. Windows reuses `MSVC.cmake`; other platforms reuse `Clang.cmake` and then add `-ipo`, `-static-intel`, `--exclude-libs,ALL`, and Intel OpenMP settings. Risk is mixed semantic inheritance: it looks like Clang but deliberately changes link/runtime behavior.

## `sources/mold/third-party/tbb/cmake/compilers/MSVC.cmake`
Windows/MSVC policy file that strips preexisting `/W[0-4]`, sets `/W4` and optional `/WX`, adds stack/DEP/ASLR/SAFESEH/CFG controls, handles Windows Store/UWD builds, enables file trimming, and chooses IPO mode for MSVC vs Clang-like frontends. It is the central Windows hardening/configuration surface. Risks are global flag rewriting and many specialized branches that mutate default libraries and platform identity.

## `sources/mold/third-party/tbb/cmake/compilers/QCC.cmake`
QNX/QCC specialization that simply includes `GNU.cmake` then unsets `TBB_COMMON_LINK_LIBS` because `dl` is unavailable. Its role is a minimal portability shim. Risk is that it only fixes one GNU assumption, so other GNU defaults may still be imperfect for QNX.

## `sources/mold/third-party/tbb/cmake/config_generation.cmake`
Defines `tbb_generate_config()`, which emits `TBBConfig.cmake`, `TBBConfigVersion.cmake`, and platform-specific `tbb.pc` files from install-layout and binary-version inputs. Key variables are OS-specific library prefixes/extensions, Windows DLL/import-lib handling, and optional “subdir” layouts like `gcc4.8` or `vc14`. Integration role is consumer package metadata generation; risk is high template/path sensitivity.

## `sources/mold/third-party/tbb/cmake/hwloc_detection.cmake`
Detects explicit or pkg-config-provided hwloc and maps discovered versions to the correct `tbbbind` library name. It can create imported `HWLOC::hwloc_<version>` targets from cached include/lib paths or fall back to `PkgConfig::HWLOC`. Study note: this is a pure integration bridge for optional binding support, and failure simply leaves hwloc integration absent.

## `sources/mold/third-party/tbb/cmake/memcheck.cmake`
Optional Valgrind integration gated by `TBB_VALGRIND_MEMCHECK`. It creates umbrella `memcheck-all`, helper `_tbb_run_memcheck`, and curated `memcheck-short` dependencies, with a special malloc-intercept option for `tbbmalloc` tests. Risk is that it assumes many `memcheck-*` targets exist elsewhere, so enablement is tightly coupled to the unseen test target graph.

## `sources/mold/third-party/tbb/cmake/packaging.cmake`
CPack metadata: sets package name/version, derives archive filename from project/system/output/build-type, and selects ZIP generation. It is packaging glue only. Risk is explicitly documented: multi-config generators are not handled well because the logic depends on `CMAKE_BUILD_TYPE`.

## `sources/mold/third-party/tbb/cmake/post_install/CMakeLists.txt`
Optional install-time code-signing hook activated by `TBB_SIGNTOOL`. It glob-recurses installed shared libraries and runs the signing tool via `install(CODE ...)`. Risk is late failure and broad file matching inside the install prefix.

## `sources/mold/third-party/tbb/cmake/python/test_launcher.cmake`
Locates a built Python TBB module under `PYTHON_MODULE_BUILD_PATH`, then runs `python -m tbb test` with `LD_LIBRARY_PATH` pointed at built binaries. It still relies on deprecated `FindPythonInterp` behavior guarded by `CMP0148`. Risks are Linux-centric library-path handling, ambiguous module selection when multiple matches exist, and an error message that references undefined `${cmd}`.

## `sources/mold/third-party/tbb/cmake/resumable_tasks.cmake`
UNIX-only compile-time probe for `getcontext` in `ucontext.h`, suppressing deprecation warnings and adding `_XOPEN_SOURCE` on Apple. If absent, it sets `TBB_RESUMABLE_TASKS_USE_THREADS` to force a thread-based fallback. Its role is feature selection for resumable tasks; the probe is intentionally narrow.

## `sources/mold/third-party/tbb/cmake/sanitize.cmake`
Global sanitizer enablement via cache variable `TBB_SANITIZE`. It validates `-fsanitize=<value>` support, sets TSAN/LSAN suppression env vars, and appends sanitizer flags to C, C++, and executable linker globals. Risk is broad global mutation rather than per-target scoping, which can surprise transitive builds.

## `sources/mold/third-party/tbb/cmake/scripts/cmake_gen_github_configs.cmake`
Standalone script to generate packaged `TBBConfig` files for Linux, Windows, and Darwin under a caller-supplied `INSTALL_DIR`. It extracts versions by regex from `version.h` and the root `CMakeLists.txt`, then forwards them to `tbb_generate_config()`. Study note: it is convenient release tooling, but regex-based source scraping is fragile.

## `sources/mold/third-party/tbb/cmake/templates/TBBConfig.cmake.in`
Main `find_package(TBB CONFIG)` template. It defaults requested components, resolves the install root, discovers release/debug libraries in platform-specific directories, creates imported `TBB::` targets, and encodes `tbbmalloc_proxy -> tbbmalloc` as an interface dependency. Risk is rigid filesystem-layout assumptions and template-time branching rather than runtime probing.

## `sources/mold/third-party/tbb/cmake/templates/TBBConfigVersion.cmake.in`
Minimal version-selection template that marks a package compatible if installed version is not less than requested version, and exact if equal. It is standard CMake package-version logic. There is no ABI-awareness beyond numeric version comparison.

## `sources/mold/third-party/tbb/cmake/test_spec.cmake`
Optional Doxygen-based test-spec generator activated by `TBB_TEST_SPEC`. It defines a `test_spec` target, supplies several `DOXYGEN_PREDEFINED_MACROS`, and configures a Doxyfile from `doc/Doxyfile.in`. Its role is documentation generation for the test layer.

## `sources/mold/third-party/tbb/cmake/toolchains/mips.cmake`
Cross-toolchain file for MIPS Linux using `mips-img-linux-gnu-*` tools rooted at `CMAKE_FIND_ROOT_PATH`. It forces `THREADS_PTHREAD_ARG=0` for old `FindThreads` behavior and injects a very specific MIPS64r6 flag set. Risk is heavy specialization to one toolchain and ABI.

## `sources/mold/third-party/tbb/cmake/toolchains/riscv64.cmake`
Cross-toolchain file for RISC-V Linux using `riscv64-unknown-linux-gnu-clang(++)` and ld under `CMAKE_FIND_ROOT_PATH`. It constrains library/include discovery to the root path and enables `rv64imafd_zba_zbb` with `lp64d`. Study note: this is a lean cross build entry point with few compatibility checks.

## `sources/mold/third-party/tbb/cmake/utils.cmake`
Shared helper macros. `tbb_remove_compile_flag` edits directory compile options and `CMAKE_CXX_FLAGS`, `tbb_install_target` centralizes install rules for shared/static/PDB/framework outputs, and `tbb_handle_ipo` turns on CMake IPO property or manual LTO flags. Risk is textual flag removal, which can be imprecise.

## `sources/mold/third-party/tbb/cmake/vars_utils.cmake`
Generates platform-specific environment setup scripts from templates under `integration/`. `tbb_gen_vars` adds a post-build call to `integration/cmake/generate_vars.cmake`, and `TBB_INSTALL_VARS` optionally installs the generated script under `env/`. Its role is developer/runtime setup convenience; the actual script content lives outside the visible subset.

## `sources/mold/third-party/tbb/examples/CMakeLists.txt`
Top-level examples driver that defines aggregate `build_examples`, `run_examples`, and `light_test_examples`, then adds many example subdirectories through `tbb_add_example`. It conditionally includes `graph/cholesky` only if three MKL libraries are found. Risk is simple env-based MKL discovery and lack of deeper validation of optional dependencies.

## `sources/mold/third-party/tbb/examples/common/cmake/common.cmake`
Reusable example CMake helpers. `set_common_project_settings` adds shared headers, finds TBB and Threads, and enforces C++11/non-GNU extensions; `add_execution_target` creates custom run targets, injecting TBB’s DLL directory into `PATH` on Windows. Integration role is the common build scaffold for examples.

## `sources/mold/third-party/tbb/examples/common/cmake/modules/FindTBB.cmake`
Fallback `FindTBB` for examples when exported config packages are unavailable. It first tries config mode, then searches environment-derived include/lib paths and constructs imported `TBB::` shared targets for release/debug builds. Risks are no explicit version handling, environment sensitivity, and a minor typo in cleanup (`_TBB_BUILD_MODESS`).

## `sources/mold/third-party/tbb/examples/common/gui/CMakeLists.txt`
Builds a UI helper library selected by `EXAMPLES_UI_MODE` across console, GDI, Direct2D, macOS Cocoa/OpenGL, or X11. Important branches configure Windows resources/DirectX SDK, X11/Xext, or macOS bundle assets and set target properties accordingly. Risk is external GUI dependency drift and a lot of platform-specific packaging logic in one file.

## `sources/mold/third-party/tbb/examples/common/gui/convideo.cpp`
Console/non-window implementation of the `video` abstraction. It allocates a raw pixel buffer, tracks FPS if enabled, and provides a `drawing_area` over the global image state, but does not actually display frames. Study note: `init_window()` returns `false` even after setup, so callers must understand this backend as a non-graphical fallback.

## `sources/mold/third-party/tbb/examples/common/gui/d2dvideo.cpp`
Direct2D-backed Windows renderer layered on `winvideo.hpp`. It creates a factory, HWND render target, and bitmap, copies `g_pImg` into the bitmap on paint, maps mouse input to image coordinates, and invalidates updated subrectangles. Risk is global COM object lifetime management and missing explicit resize reallocation.

## `sources/mold/third-party/tbb/examples/common/gui/gdivideo.cpp`
GDI+ Windows renderer. It wraps `g_pImg` in a `Gdiplus::Bitmap`, repaints only invalidated regions, forwards mouse and key events, and cleans up GDI+ on termination. Integration role is the simpler Windows graphics backend.

## `sources/mold/third-party/tbb/examples/common/gui/macvideo.cpp`
macOS/iOS-oriented backend using a global buffer, a detached pthread for `on_process`, and external Cocoa entrypoints like `cocoa_main`, `on_mouse_func`, and `on_key_func`. It also updates a shared `window_title` string for FPS display. Risks are loose cross-thread coordination and manual heap ownership for `window_title`.

## `sources/mold/third-party/tbb/examples/common/gui/video.hpp`
Core GUI abstraction header defining `drawing_memory`, `video`, and `drawing_area`, along with platform-specific includes and an optional `WinMain` adapter. Important symbols are `video::get_color`, `get_drawing_memory`, raw packed-pixel writes, and event hooks `on_mouse`, `on_key`, `on_process`. Study note: all backends share the same global-buffer model, so this header explains their common assumptions.

## `sources/mold/third-party/tbb/examples/common/gui/winvideo.hpp`
Large inline Win32 runtime for the GUI examples. It handles class registration, window creation, console redirection, event/message pumping, threaded processing via `CreateThread`, FPS/update accounting, and wakeup synchronization. Risks include benign data races (`g_updates`), many globals, and forceful shutdown via `exit(1)` if the worker thread does not terminate promptly.

## `sources/mold/third-party/tbb/examples/common/gui/xcode/tbbExample/OpenGLView.h`
Objective-C declaration for platform-specific OpenGL view wrappers. iPhone uses `UIView` plus touch handling; macOS uses `NSOpenGLView` plus mouse/key/resize hooks. It is interface-only glue for the Cocoa frontend.

## `sources/mold/third-party/tbb/examples/common/gui/xcode/tbbExample/tbbAppDelegate.h`
Objective-C app delegate declarations for iOS and macOS example apps. The macOS variant exposes an `NSWindow` outlet and `applicationShouldTerminateAfterLastWindowClosed:`. Its role is application shell wiring rather than algorithmic logic.

## `sources/mold/third-party/tbb/examples/common/gui/xvideo.cpp`
X11 backend with optional MIT-SHM and shared-pixmap acceleration, plus fallback to generic `XImage`. Important symbols are `vidtype`, `xerr_handler`, global `pthread_mutex_t`, and runtime handling of `WM_DELETE_WINDOW`. Risk is the most complex backend here: multiple resource modes, runtime SHM failure cases, and cross-thread display access guarded by a mutex.

## `sources/mold/third-party/tbb/examples/common/utility/fast_random.hpp`
Small deterministic RNG utility based on a linear congruential update and a static prime table. `FastRandom` exposes `get()` and `get(seed)` and relies on `internal::GetPrime`. It is a demo helper, not a high-quality or secure RNG.

## `sources/mold/third-party/tbb/examples/common/utility/get_default_num_threads.hpp`
Single-function helper returning `oneapi::tbb::this_task_arena::max_concurrency()`. Examples use it as the source of the `"auto"` thread count. Its behavior therefore reflects TBB runtime policy, not a raw hardware query.

## `sources/mold/third-party/tbb/examples/common/utility/utility.hpp`
Shared example utility header providing typed CLI parsing, positional/named argument registration, validation, thread-range syntax parsing, elapsed-time reporting, relative-error measurement, and small numeric helpers. Important symbols are `cli_argument_pack`, `thread_number_range`, `thread_range_step`, and `measurements`. Risk is that a lot of behavior is header-defined and global/static, so semantic consistency depends on careful reuse.

## `sources/mold/third-party/tbb/examples/concurrent_hash_map/count_strings/CMakeLists.txt`
Builds the `count_strings` example, links TBB and Threads, and defines normal/performance run targets. It uses the shared example macros from `../../common/cmake/common.cmake`. This is straightforward example-specific build glue.

## `sources/mold/third-party/tbb/examples/concurrent_hash_map/count_strings/count_strings.cpp`
Parallel word-frequency demo using `oneapi::tbb::concurrent_hash_map`. Key pieces are `MyString` with `tbb_allocator`, the `Tally` functor over `blocked_range<MyString*>`, pseudo-word generation tables, CLI flags, and `global_control` for thread limiting. Risk/study note: collision counting is only approximate (`hash & 0xFFFF`), and the fallback `std::hash<std::basic_string>` specialization is demo-friendly but not something to copy into production lightly.

## `sources/mold/third-party/tbb/examples/concurrent_priority_queue/shortpath/CMakeLists.txt`
Build file for `shortpath`, linking TBB and Threads and defining example/perf run targets. It is standard example harness code. No special configuration beyond shared macros.

## `sources/mold/third-party/tbb/examples/concurrent_priority_queue/shortpath/shortpath.cpp`
Shortest-path demo using `concurrent_priority_queue`, `task_group`, per-vertex `spin_mutex` locks, and parallel graph construction. Core symbols are `open_set`, `shortpath_helper`, `g_distance`, `f_distance`, `predecessor`, and spawn throttling with `num_spawn`/`max_spawn`. Risk is subtle coordination: correctness depends on relaxed task spawning and careful stale-entry pruning via `f_distance`.

## `sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/CMakeLists.txt`
Builds three tutorial binaries: `sub_string_finder_simple`, `sub_string_finder_extended`, and `sub_string_finder_pretty`, then groups them under a custom `sub_string_finder` target. It also defines normal and light-test run targets. Study note: multiple `project()` calls in one file are unusual but harmless here.

## `sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/sub_string_finder.cpp`
Minimal `parallel_for` tutorial over a Fibonacci-like string sequence. `SubStringFinder` computes, for each offset, the longest matching substring elsewhere in the string and stores max length/position arrays; `silent` is the only CLI option. Risk is cubic work complexity and a slightly non-intuitive length convention because it stores `k`, not `k + 1`.

## `sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/sub_string_finder_extended.cpp`
Extended tutorial variant that compares serial and parallel implementations and prints timing-based speedup. It switches the worker to raw pointers for compatibility with offload-style execution and validates both result arrays. Study note: this is the clearest file for understanding the pedagogical intent of the example.

## `sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/sub_string_finder_pretty.cpp`
Visualization version of the substring finder that prints the source string along with underscore and asterisk overlays for each match. Algorithmically it is similar to the simple version, but it records match length as `k + 1`, which is easier to interpret. Its role is teaching/debug output, not benchmarking.

## `sources/mold/third-party/tbb/examples/graph/binpack/CMakeLists.txt`
Builds the `binpack` flow-graph example and defines normal/perf run targets. It links TBB and Threads through the shared example helper layer. No extra dependencies beyond the standard example scaffold.

## `sources/mold/third-party/tbb/examples/graph/binpack/binpack.cpp`
Heuristic bin-packing demo built on `oneapi::tbb::flow::graph`. Important symbols are the node typedefs (`value_source`, `value_pool`, `bin_packer`, `bin_buffer`, `bin_writer`), `bin_filler`, `item_generator`, and `bin_printer`, plus globals controlling `desired_bin_capacity`, `num_bin_packers`, and `optimality`. Risks are many mutable globals and the use of a sentinel item `desired_bin_capacity + 1` plus `remove_edge()` deactivation, which makes the control flow clever but non-obvious.

## `sources/mold/third-party/tbb/examples/graph/cholesky/CMakeLists.txt`
Builds a Cholesky example from `init.cpp` and `cholesky.cpp`, linking against three MKL libraries plus TBB and Threads. It fails configuration only if all three MKL libraries are missing. Risk: the check is too weak for the later link step, because partially found MKL components can still let configuration succeed and then fail at link time.
