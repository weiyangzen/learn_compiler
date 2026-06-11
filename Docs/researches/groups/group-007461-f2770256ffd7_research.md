## `sources/perfetto/gn/standalone/glob.py`
- Small GN helper that walks `--root` with `os.walk`, filters files via repeated `--filter` `fnmatch` patterns, prunes directories listed in `--exclude`, and optionally emits a make-style depfile header via `--deps`. `make_parent_dirs` ensures `--output` parent directories exist.
- Integration is limited to GN `action`-style inputs, explicitly not source globbing for targets because untracked files can perturb builds. Risks: filter matching uses full discovered path, exclude checks use relative subdir paths, and output file is not explicitly closed when not stdout.

## `sources/perfetto/gn/standalone/hash_file.py`
- Minimal Python 3 utility that prints the first 16 hex chars of a SHA-256 over a file’s bytes. It is designed to fold file content changes into compiler command lines.
- Integration point is sanitizer ignorelist hashing in GN to invalidate `ccache` when flag-referenced files change. Risks: no argument validation or error handling; whole file is read into memory at once.

## `sources/perfetto/gn/standalone/libc++/BUILD.gn`
- Defines a `config("config")` and `group("deps")` gated by `use_custom_libcxx`. The config disables standard C++ include/lib defaults, points includes at checked-in `libcxx`/`libcxxabi`, adds debug-only lightweight libc++ assertions, and links `dl`.
- Integration role is to switch standalone builds onto checked-in libc++ and avoid simultaneous `libstdc++`/`libc++` linkage. Risk surface is ABI/linker sensitivity: `-nostdinc++` and `-nostdlib++` make the build rely entirely on the configured prefixes.

## `sources/perfetto/gn/standalone/libc++/libc++.gni`
- Declares `use_custom_libcxx` and `custom_libcxx_is_static`, defaulting custom libc++ on hermetic Linux clang non-WASM builds and disabling static mode under sanitizers. Also exports `libcxx_prefix` and `libcxxabi_prefix`.
- This file encodes the policy reasons for checked-in libc++: sanitizer instrumentation compatibility and inconsistent Linux `libstdc++` availability. Study note: sanitizer/toolchain logic here directly feeds the `BUILD.gn` config above.

## `sources/perfetto/gn/standalone/proto_library.gni`
- Core GN template for protobuf generation. It accepts `.proto` sources, optional import dirs, descriptor-only mode, optional plugin execution, and can either emit generated `.pb.{h,cc}` plus a `source_set`, or only run an `action` for descriptors/plugins.
- Dependencies include `//gn/run_binary.py`, host/target `protoc`, `//gn:protobuf_lite`, plugin host labels, and `perfetto_use_system_protobuf`. Risks: behavior is highly mode-dependent (`generate_cc`, `generate_descriptor`, plugin variants), import/include propagation is subtle, and `generate_python` is explicitly unsupported in standalone builds.

## `sources/perfetto/gn/standalone/run_java_protoc.py`
- Wrapper around `protoc --java_out` that computes the transitive import closure from root protos by parsing `import "..."` lines and only following imports under `protos/perfetto/`. It then invokes `protoc` on the full closure and touches a stamp file.
- Integration solves the fact that `protoc` only emits for command-line roots. Risks: import parsing is regex-based and intentionally narrow, missing files are silently skipped during closure building, and only the `protos/perfetto/` subtree participates.

## `sources/perfetto/gn/standalone/sanitizers/BUILD.gn`
- Defines sanitizer build plumbing: `group("deps")` for executable link deps, `copy` rules for Android runtime libraries and ignorelist propagation, `config("sanitizers_cflags")` for compile instrumentation, and `config("sanitizers_ldflags")` for link-time sanitizer runtimes.
- Important detail is `exec_script("//gn/standalone/hash_file.py", ...)` injecting `PERFETTO_SANITIZERS_IGNORELIST_HASH` so `ccache` notices ignorelist edits. Risks: compile and link sanitizer selections intentionally differ in some cases (`lsan` links `asan`), and Android runtime handling depends on shared vs static sanitizer runtime layout.

## `sources/perfetto/gn/standalone/sanitizers/sanitizers.gni`
- Computes sanitizer runtime library naming and location from `is_asan`/`is_tsan`/`is_ubsan` plus target OS. It declares `sanitizer_lib_dir`, `sanitizer_lib`, and `sanitizer_lib_dir_is_static`.
- Integration feeds the `BUILD.gn` copy/link rules. Study note: Linux is special-cased to static archives and leaves `sanitizer_lib_dir` effectively unused.

## `sources/perfetto/gn/standalone/sanitizers/vars.gni`
- Central sanitizer/fuzzer args file declaring booleans like `is_asan`, `is_tsan`, `is_fuzzer`, `use_libfuzzer`, `link_fuzzer`, and derived `using_sanitizer`. It also contains platform/compiler assertions.
- Integration role is global feature selection across toolchain and libc++ logic. Risks: `using_sanitizer` is restricted to `default_toolchain`, so host tools are intentionally unsanitized unless explicitly changed.

## `sources/perfetto/gn/standalone/toolchain/BUILD.gn`
- Main standalone toolchain definition. It derives host compiler tools, guesses cross-compilation target triplets/sysroots, defines generic `gcc_like_toolchain`, instantiates target/host/WASM toolchains, and provides a separate MSVC toolchain.
- Important symbols are the many GN args (`cc`, `cxx`, `target_triplet`, `sysroot`, `extra_*flags`) and the concrete `tool("cc"/"cxx"/"link"/...)` command templates. Risks: many branches encode platform assumptions, strip/linker behavior differs by OS, and cross-toolchain correctness depends on inferred triplets and sysroots.

## `sources/perfetto/gn/standalone/toolchain/linux_find_llvm.py`
- Searches `PATH` for `clang` then versioned `clang-*`, filters out non-compiler tools, runs `-print-resource-dir`, and prints three lines: LLVM resource dir, chosen `clang`, and matching `clang++`.
- This is used by `llvm.gni` to locate a non-hermetic system clang on Linux. Risks: first viable candidate wins, output protocol is positional, and discovery is only as robust as naming conventions on `PATH`.

## `sources/perfetto/gn/standalone/toolchain/llvm-strip.py`
- Tiny `exec()` wrapper that runs `llvm-objcopy` with `argv0` forced to `llvm-strip`, relying on LLVM frontend mode switching by executable name.
- Integration is in Linux strip command generation where hermetic `llvm-objcopy` must behave like `strip`. Risk is low but behavior depends on LLVM’s argv0-sensitive frontend contract.

## `sources/perfetto/gn/standalone/toolchain/llvm.gni`
- Declares `is_hermetic_clang`, `non_hermetic_clang_stdlib`, and exports tool paths like `linux_clang_bin`, `linux_llvm_objcopy`, `win_clang_bin`, `mac_clangrt_dir` depending on host OS and hermetic/system compiler choice.
- Integration binds the abstract toolchain logic in `toolchain/BUILD.gn` to concrete LLVM installations. Risks: system-clang probing uses exec scripts, Windows assumes PATH or checked-in LLVM, and comments indicate some override/manual setup paths.

## `sources/perfetto/gn/standalone/toolchain/mac_find_llvm.py`
- Uses `xcrun -f clang++` to discover the active Apple toolchain, then glob-searches for `lib/clang/*/lib/darwin` and prints SDK/toolchain info lines.
- It feeds `llvm.gni` on macOS. Risks: output mixes bytes/decoded strings, assumes a matching glob exists, and does only minimal error reporting.

## `sources/perfetto/gn/standalone/toolchain/msvc.gni`
- Windows host helper that runs `win_find_msvc.py` and derives SDK/lib/include/bin paths such as `win_sdk_lib_dir`, `win_msvc_bin_dir`, and `win_msvc_sys_lib_flags`.
- Integration supports both MSVC and `clang-cl` builds by exporting library/include path state. Risks: discovery assumes specific Visual Studio/SDK installation layouts and comments note weak error reporting/manual override expectations.

## `sources/perfetto/gn/standalone/toolchain/win_find_msvc.py`
- Searches standard Windows SDK and Visual Studio install locations, picks the highest semantic version subdir containing expected libraries, and prints SDK base, SDK version, and MSVC path.
- It intentionally never fails hard so GN can still allow manual overrides. Risks: directory search is heuristic, limited to a fixed list of VS years/editions, and documentation typo/comments suggest this is utility code rather than a hardened locator.

## `sources/perfetto/gn/standalone/wasm.gni`
- Standalone WASM template wrapping Emscripten builds. It configures environment/filesystem exposure, debug vs optimized linker flags, optional JS libraries, `.js` executable emission, dummy `.wasm` action outputs, and a copied `.d.ts`.
- Integration relies on `wasm_toolchain`/`wasm_memory64_toolchain` from `wasm_vars.gni` and `toolchain/BUILD.gn`. Risks: many runtime semantics are encoded in linker flags (`FILESYSTEM=0`, `MODULARIZE=1`, closure compilation, memory size), so downstream JS must respect the exported runtime surface.

## `sources/perfetto/gn/standalone/wasm_typescript_declaration.d.ts`
- TypeScript declaration for Emscripten-generated modules, modeling the async module factory, runtime methods (`ccall`, `callMain`, `addFunction`, `HEAPU8`, `FS`), and the optional `instantiateWasm` hook.
- Integration documents the JS/WASM ABI expected by Perfetto’s web-side code. Study note: the types assume `WASM_ASYNC_COMPILATION=1` and always model the loader as promise-returning.

## `sources/perfetto/gn/test.gni`
- Defines a portable `test` template and `perfetto_unittest_source_set` depending on whether Perfetto is standalone, in Chromium, or embedded. Standalone makes tests real executables; embedder mode can collapse them to inert groups.
- Integration prevents unit tests from being auto-built in some embedder configurations. Risk is behavioral divergence across build environments: the same target name may be executable, delegated to Chromium, or a no-op group.

## `sources/perfetto/gn/wasm.gni`
- Front-door WASM template selector: standalone imports the real standalone `wasm.gni`; non-standalone defines a dummy `wasm_lib` template to suppress GN warnings.
- Integration decouples shared build files from standalone-only WASM machinery. Study note: in non-standalone builds, `wasm_lib` does not produce a true WASM artifact.

## `sources/perfetto/gn/wasm_vars.gni`
- Declares canonical toolchain labels for 32-bit and memory64 WASM and derives `is_wasm`, `is_wasm_memory32`, and `is_wasm_memory64` from `current_toolchain`.
- This is small but foundational: many GN files branch on these booleans. Risk is mostly conceptual, since toolchain identity rather than target OS drives the WASM mode.

## `sources/perfetto/gn/write_buildflag_header.py`
- Generates `perfetto_build_flags.h` from an `--rsp` response file containing `--flags key=value ...`. It normalizes `true/false` to `1/0`, emits `PERFETTO_BUILDFLAG_DEFINE_*` macros, and builds a `kPerfettoBuildFlags` array containing only boolean flags.
- Integration is the source of generated build-flag headers used by C/C++. Risks: non-boolean flags are defined but excluded from the runtime array, `_escape_value` is currently unused, and header guard naming is based on output path text.

## `sources/perfetto/include/perfetto/base/BUILD.gn`
- Declares the public `source_set("base")` headers under `include/perfetto/base` and exports `../public:base`.
- Integration role is packaging: it makes these headers part of the stable include surface. Study note: this file has no implementation sources, so many APIs here are declarations/macros only.

## `sources/perfetto/include/perfetto/base/build_config.h`
- Central preprocessor feature matrix for OS, compiler, Android build flavor, and CPU architecture. It defines `PERFETTO_BUILDFLAG(flag)` indirection and includes generated `perfetto_build_flags.h` from the active build system.
- Integration is pervasive: nearly every header here branches on these macros. Risks: correctness depends on preprocessor environment and include-path selection for the generated flags header; unsupported targets fail at preprocess time.

## `sources/perfetto/include/perfetto/base/build_configs/android_tree/perfetto_build_flags.h`
- Generated Android in-tree build flags header defining many `PERFETTO_BUILDFLAG_DEFINE_*` macros and a runtime `kPerfettoBuildFlags` table of boolean-valued flags.
- Integration hardcodes an Android-tree feature profile: IPC, heapprofd, traced perf, verbose logs, PCRE2 enabled, etc. Study note: expression-valued macros such as `PERFETTO_WATCHDOG` depend on OS macros from `build_config.h`.

## `sources/perfetto/include/perfetto/base/build_configs/bazel/perfetto_build_flags.h`
- Generated Bazel build flags header analogous to the Android one but with a different feature profile: standalone build on, start daemons on, local symbolizer/LLVM demangle on, RE2 on, PCRE2 off, and many tracing daemons off.
- Integration provides a checked-in build-flags baseline for Bazel consumers. Risk is configuration drift: it must stay aligned with the intended Bazel build feature set.

## `sources/perfetto/include/perfetto/base/compiler.h`
- Compiler abstraction header defining assumptions and attributes such as `PERFETTO_ASSUME`, `PERFETTO_WARN_UNUSED_RESULT`, sanitizers poison/unpoison helpers, `PERFETTO_EXPORT_ENTRYPOINT`, and endianness detection. It also provides `ignore_result`.
- Integration is low-level and ABI-adjacent because these macros shape visibility, UB suppression, sanitizer hooks, and debug identifiers. Risks: heavy compiler-specific branching and some helpers only exist on Clang/MSVC/GNU subsets.

## `sources/perfetto/include/perfetto/base/export.h`
- Defines `PERFETTO_EXPORT_COMPONENT` based on `PERFETTO_COMPONENT_BUILD` and `PERFETTO_IMPLEMENTATION`, delegating to public ABI export/import macros when building components.
- Integration is symbol-visibility control for shared/component builds. Study note: in non-component builds it collapses to empty unless pre-overridden.

## `sources/perfetto/include/perfetto/base/flat_set.h`
- Header-only sorted-vector set for small/hot working sets with duplicate-heavy insertion patterns. Key operations are `find`, `insert`, `erase`, and iteration over `entries_`.
- Integration role is performance-oriented container replacement for small sets. Risks: O(N) inserts/erases, requires `T` to be orderable/equality comparable, and no iterator stability guarantees.

## `sources/perfetto/include/perfetto/base/logging.h`
- Main logging/assertion macro layer. It computes `PERFETTO_DCHECK_IS_ON` and `PERFETTO_DLOG_IS_ON` from build flags, supports Android async-safe logging, exposes callback/log function declarations, and defines `PERFETTO_LOG`/`ELOG`/`CHECK`/`FATAL` families.
- Integration touches crash behavior and diagnostics across the codebase. Risks: behavior changes significantly by build flags and platform, `PERFETTO_IMMEDIATE_CRASH` is intentionally trap-based, and log ring-buffer crash serialization is only conditionally available.

## `sources/perfetto/include/perfetto/base/platform_handle.h`
- Defines `PlatformHandle`/`SocketHandle` as Windows HANDLE-like types or POSIX ints, plus `PlatformHandleChecker` and `ClosePlatformHandle` declaration.
- Integration abstracts only non-POSIX Windows HANDLE semantics, not general file descriptors. Study note: comments explicitly warn against blindly replacing `int fd` with this type.

## `sources/perfetto/include/perfetto/base/proc_utils.h`
- Declares `PlatformProcessId` and inline `GetProcessId()` for Fuchsia, Windows, and POSIX. It avoids `windows.h` by forward-declaring `GetCurrentProcessId`.
- Integration is a lightweight cross-platform process-ID abstraction. Risk is mostly type variance: Fuchsia uses `zx_handle_t`, Windows widens to `uint64_t`, POSIX uses `pid_t`.

## `sources/perfetto/include/perfetto/base/status.h`
- Defines `perfetto::base::Status`, a small success/error object with message plus optional typed payloads, and declares `ErrStatus(...)`. It supports copy/move and payload add/get/erase operations.
- Integration is the base error transport API for richer-than-bool failures. Risks: payload semantics are only meaningful on error states, implementation of payload operations is elsewhere, and error construction enforces non-empty messages.

## `sources/perfetto/include/perfetto/base/task_runner.h`
- Pure virtual interface for posting immediate/delayed tasks and file-descriptor watches on a single logical sequence, with `RunsTasksOnCurrentThread()` for same-sequence optimization.
- Integration is central to embeddable runtime scheduling and IPC watch delivery. Study note: comments state tasks are never run synchronously from `PostTask`, which is an important contract for callers.

## `sources/perfetto/include/perfetto/base/template_util.h`
- Small C++14/20 compatibility utilities: `priority_tag`, `enable_if_t`, `decay_t`, `remove_cvref_t`, and `is_specialization`.
- Integration is metaprogramming support for public/internal templates. Risk is low; this file is purely compile-time scaffolding.

## `sources/perfetto/include/perfetto/base/thread_annotations.h`
- Thread-safety annotation macro layer copied from Chromium/Abseil style, with optional activation only on Clang when `PERFETTO_THREAD_SAFETY_ANNOTATIONS` is enabled. It also exposes TSAN mutex hook macros when `THREAD_SANITIZER` is defined.
- Integration is documentation/static-analysis support rather than runtime logic. Risks: annotations are intentionally no-ops on most builds, and comments note use of deprecated Clang spellings for ecosystem compatibility.

## `sources/perfetto/include/perfetto/base/thread_utils.h`
- Cross-platform `PlatformThreadId` and `GetThreadId()` abstraction covering Linux, Android, QNX, Fuchsia, Apple, Windows, NaCl, FreeBSD, and a pthread fallback.
- Integration is identity plumbing for logging, tracing, and threading utilities. Risks: exact ID semantics differ by OS, and Fuchsia’s version is only declared here because implementation caches internally.

## `sources/perfetto/include/perfetto/base/time.h`
- Cross-platform time utility header defining duration aliases and many inline clocks: wall, raw, boot, thread CPU, process CPU, plus helpers like `MkTime`, `TimeGm`, `Rdtsc`, and formatting/timezone declarations.
- Integration is substantial because clock source selection varies by OS/WASM/arch. Risks: some functions are declarations only, suspend-counting support is absent on several platforms, and x86 TSC access is architecture/compiler gated.

## `sources/perfetto/include/perfetto/ext/base/BUILD.gn`
- Packages the larger `ext/base` header surface, conditionally adds `unix_socket.h` when IPC is enabled, optionally links Android flag C lib, and exports ASAN instrumentation config plus dependency on `../../base`.
- Integration distinguishes the lean `base` headers from richer convenience/container/platform extensions. Study note: `regex` and `version` are split into separate source sets.

## `sources/perfetto/include/perfetto/ext/base/android_utils.h`
- Declares Android system-property access (`GetAndroidProp`) and cross-platform system metadata structs/functions (`Utsname`, `SystemInfo`, `GetUtsname`, `GetSystemInfo`, `GetPerfettoMachineName`).
- Integration is device/environment introspection. Risks: many fields are optional, Android-only property lookup is guarded out elsewhere, and implementations are not visible here.

## `sources/perfetto/include/perfetto/ext/base/base64.h`
- Declares size helpers and encode/decode APIs for Base64 over raw buffers and `StringView`, returning lengths or `std::optional<std::string>` for decoded data.
- Integration is simple utility code with no build special cases. Study note: caller-managed buffer variants do not null-terminate and return `-1` on failure.

## `sources/perfetto/include/perfetto/ext/base/bits.h`
- Bit-manipulation helpers for count-leading/trailing zeros and `AllBitsSet`, with x64 optimized implementations using `_lzcnt`/`_tzcnt` when `PERFETTO_X64_CPU_OPT` is enabled, compiler builtins otherwise, and MSVC fallbacks.
- Integration is performance-sensitive low-level support used by containers like `flat_hash_map`. Risks: ISA-specific intrinsics require matching build flags and architecture assumptions.

## `sources/perfetto/include/perfetto/ext/base/circular_queue.h`
- Header-only ring-buffer queue supporting push-back, pop-front, random access, sorting-compatible iterators, insertion before/after iterators, growth/shrink, and move/copy semantics. It uses monotonic 64-bit logical indices plus power-of-two capacity for cheap wraparound.
- Integration role is a cache-friendly queue/container. Risks: iterator invalidation on mutation, manual placement new/destruction logic, and debug-only generation checks mean correctness relies on strict internal invariants.

## `sources/perfetto/include/perfetto/ext/base/clock_snapshots.h`
- Declares `ClockReading`, `ClockSnapshotVector`, and `CaptureClockSnapshots()` for built-in clock-domain sampling.
- Integration likely supports trace clock snapshot emission, but only the API surface is visible here. Study note: `clock_id` is documented as matching protobuf builtin clock IDs.

## `sources/perfetto/include/perfetto/ext/base/container_annotations.h`
- Defines ASAN contiguous-container annotation macros that become real sanitizer calls only under non-Windows address-sanitized builds, and otherwise no-op.
- Integration is diagnostic hardening for custom containers. Risk is platform/toolchain divergence: annotations intentionally disappear on unsupported or uninstrumented builds.

## `sources/perfetto/include/perfetto/ext/base/cpu_info.h`
- Declares a parsed `/proc/cpuinfo` representation in `CpuInfo` plus `ParseCpuInfo` and `ReadCpuInfo`.
- Integration is Linux/Android-oriented CPU feature discovery. Risks: parsing behavior and feature-bit encoding are implementation-defined elsewhere; `features`/`arm_cpuid` suggest ABI relevance for trace compatibility.

## `sources/perfetto/include/perfetto/ext/base/cpu_info_features_allowlist.h`
- Defines append-only `kCpuInfoFeatures` string array, currently `mte` and `mte3`, with explicit compatibility warnings not to remove or reorder entries.
- Integration is trace ABI sensitive: both `traced_probes` and `trace_processor` index these features by position. Major risk is compatibility breakage if ordering changes.

## `sources/perfetto/include/perfetto/ext/base/crash_keys.h`
- Declares `CrashKey`, a globally-registered crash-report metadata primitive supporting int/string values and RAII clearing via `ScopedClear`. Storage uses relaxed atomics to stay async-crash friendly.
- Integration is directly tied to logging/crash reporting. Risks: intentionally weak consistency across threads, fixed max string size (`32`), and correct use requires long-lived static instances.

## `sources/perfetto/include/perfetto/ext/base/ctrl_c_handler.h`
- Declares `InstallCtrlCHandler(CtrlCHandlerFunction)` with platform comment notes for signal vs console-control handling.
- Integration is process-control plumbing for tools/daemons. Study note: the callback is required to be async-safe.

## `sources/perfetto/include/perfetto/ext/base/dynamic_string_writer.h`
- Header-only high-throughput string builder with append routines for chars, strings, integers, padded integers, hex, doubles, bools, and owned C-string export. It avoids repeated `sprintf` overhead in heavy formatting paths.
- Integration is performance-oriented, especially in trace processor. Risks: some helpers still use stack formatting utilities, padding logic is template-heavy, and correctness depends on manual numeric formatting code.

## `sources/perfetto/include/perfetto/ext/base/endian.h`
- Little-endian-only byte-swap helpers `HostToBE*` and `BE*ToHost` using compiler builtins or MSVC intrinsics. It fails compilation on non-little-endian targets.
- Integration is binary encoding/decoding support. Risk is explicit portability limitation: big-endian architectures are unsupported by this header.

## `sources/perfetto/include/perfetto/ext/base/event_fd.h`
- Declares `EventFd`, a pollable wakeup primitive backed by `eventfd` where available and a pipe fallback on non-Linux UNIX platforms. Exposes `fd()`, `Notify()`, and `Clear()`.
- Integration is task-runner/IPC wakeup infrastructure. Risks: implementation is elsewhere, behavior differs by platform backend, and Windows/non-Linux handling is intentionally abstracted.

## `sources/perfetto/include/perfetto/ext/base/file_utils.h`
- Large cross-platform file/path utility API: read/write wrappers, open/close, mkdir/rmdir, basename/dirname, recursive file listing, permission setting, file size, and Linux-only file-creation watching with `LinuxFileWatch`.
- Integration spans low-level IO, platform-handle normalization, and task-runner-based inotify callbacks. Risks: semantics vary across blocking/nonblocking handles and OSes, many functions return `Status`/`optional` instead of throwing, and watcher support is intentionally limited to Linux/Android filesystems.

## `sources/perfetto/include/perfetto/ext/base/flags.h`
- Provides feature-flag access macros. On Android in-tree builds it consumes generated `perfetto_flags.h`; elsewhere it defines fallback `PERFETTO_FLAGS_*` macros in terms of build flags and constants.
- Integration bridges Android `aconfig` style flags and non-Android builds. Risk is divergence between generated Android flags and fallback definitions if not kept in sync.

## `sources/perfetto/include/perfetto/ext/base/flat_hash_map.h`
- Introduces `FlatHashMapV2`, a newer Swiss-table-style hashmap with control bytes, SIMD/SWAR probing groups, tombstones, heterogeneous lookup support, and open addressing; but the public alias `FlatHashMap` still points to `FlatHashMapV1`. It depends on `bits.h`, `murmur_hash.h`, `StringView`, and compiler/perf macros.
- Integration role is experimental/performance-oriented container evolution. Risks: complex manual memory/control-byte management, subtle tombstone/clone/probing invariants, and ABI/user expectations are intentionally conservative since the default alias has not switched yet.

## `sources/perfetto/include/perfetto/ext/base/flat_hash_map_v1.h`
- Existing open-addressing hashmap implementation with configurable probing (`LinearProbe`, `QuadraticProbe`, `QuadraticHalfProbe`) and optional `AppendOnly` mode. It stores tags, keys, and values in separate arrays and tracks `max_probe_length_`, tombstones, and load limits.
- Integration is the active `FlatHashMap` backend. Risks: manual lifetime management, probe/load heuristics affect performance/pathology behavior, and `AppendOnly` disables erase semantics entirely.
