## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/BUILD.gn`
- Purpose: defines the JNI-facing Perfetto tracing wrapper as two `source_set`s: public headers in `perfetto_sdk_for_jni_public`, implementation in `perfetto_sdk_for_jni`, plus a dedicated unittest target.
- Important config: hard-gated by `assert(enable_perfetto_android_java_sdk)`; implementation links `default_deps` plus Perfetto public C/ABI headers, with a comment explaining split static vs dynamic linkage needs between tests and JNI consumers.
- Integration/risks/study notes: tests depend on trace protos, `src/base`, and `src/android_sdk/shared_lib`; the public-header-only dep is deliberate build glue, so this file matters for ABI packaging and link-mode correctness more than feature logic.

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.cc`
- Purpose: implements a thin C++ wrapper layer over Perfetto’s public C track-event/tracing-session ABI for Java/JNI ownership patterns.
- Important symbols: `register_perfetto`, `trace_event`, `get_process_track_uuid`, `get_thread_track_uuid`, `activate_trigger`, plus wrapper classes `Extra`, `Category`, `Flow`, `NamedTrack`, `RegisteredTrack`, `Proto`, `ProtoFieldNested`, and `Session`.
- Dependencies/integration/risks/study notes: heavily depends on `perfetto/public/*` ABI structs/functions; wrappers mostly hold raw ABI unions and publish/delete them for Java GC callbacks. Notable risks: `register_perfetto` is `std::call_once` so later calls cannot change backend choice; `trace_event` assumes non-null `extra` and mutates it by appending a null terminator; wrapper objects rely on external lifetime discipline because they store raw pointers into vectors/strings.

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.h`
- Purpose: declares the JNI-managed native tracing API and documents the ownership model where Java/`NativeAllocationRegistry` frees native objects via `delete_*` callbacks.
- Important symbols/config: `DISALLOW_COPY_AND_ASSIGN` macro; free functions for registration, event emission, UUID lookup, and trigger activation; wrapper classes around Perfetto HL extras, categories, tracks, proto fields, and `Session`.
- Dependencies/integration/risks/study notes: includes public track-event/session ABI headers directly, so it is part of the native interface surface. Study the raw `get()` accessors: Java-side code is expected to fill ABI unions correctly, which makes correctness depend on exact field/type initialization rather than type-safe C++ constructors.

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk_unittest.cc`
- Purpose: end-to-end test for the JNI wrapper path using an in-process tracing session and decoded Perfetto trace protos.
- Important symbols: helpers `StartTracing`, `StopTracing`, `packet_to_string`, and test `TracingSdkForJniTest.mySimpleTest`, which emits a slice begin/end with two debug annotations.
- Dependencies/integration/risks/study notes: depends on shared-lib test helpers and generated trace protos; validates category registration, event emission, interned names/categories, and debug annotation payloads. Coverage is narrow: one happy-path slice flow, no negative tests around ownership, unregistration, counters, tracks, or proto extras.

## `sources/perfetto/src/android_stats/BUILD.gn`
- Purpose: builds Android stats/logging support as `perfetto_atoms` (header-only enum carrier) and `android_stats` (helper implementation).
- Important config: `android_stats` always exposes `:perfetto_atoms`, but only adds `android_internal` loader/header deps when `is_android && perfetto_build_with_android`.
- Integration/risks/study notes: this target is mostly platform gating and packaging; behavior intentionally degrades to no-op outside Android-tree builds, so build flags decide whether statsd integration is present at all.

## `sources/perfetto/src/android_stats/perfetto_atoms.h`
- Purpose: defines numeric enums mirrored from Android statsd atoms protobufs.
- Important symbols: `enum class PerfettoStatsdAtom` and `enum PerfettoTriggerAtom`, with comments tying values to `frameworks/proto_logging/stats/atoms.proto`.
- Dependencies/integration/risks/study notes: this is effectively ABI/config data, not logic. Main risk is numeric drift: any mismatch with the external proto enum breaks logging semantics silently because callers pass raw IDs into statsd.

## `sources/perfetto/src/android_stats/statsd_logging_helper.cc`
- Purpose: conditionally forwards Perfetto upload/trigger events into Android internal statsd logging functions.
- Important symbols: `MaybeLogUploadEvent` and `MaybeLogTriggerEvent`; Android builds use `PERFETTO_LAZY_LOAD` to resolve `android_internal::StatsdLog*` functions at runtime, non-Android builds compile no-op versions.
- Dependencies/integration/risks/study notes: depends on build flags plus lazy-loaded internal symbols, so failure to load just drops logs without surfacing errors. This keeps non-Android builds linkable but makes observability best-effort.

## `sources/perfetto/src/android_stats/statsd_logging_helper.h`
- Purpose: declares the statsd logging helper API and documents that it is active only for in-tree Android builds.
- Important symbols: `MaybeLogUploadEvent` with default empty `trigger_name`, and `MaybeLogTriggerEvent`.
- Dependencies/integration/risks/study notes: callers can invoke these unconditionally because the implementation is platform-gated to no-op elsewhere; that simplifies integration but can hide missing Android-tree linkage during testing.

## `sources/perfetto/src/base/BUILD.gn`
- Purpose: central build manifest for Perfetto base utilities, auxiliary components (`clock_snapshots`, `version`, `unix_socket`), tests, and benchmarks.
- Important config: large platform-conditioned source lists (`_subprocess_supported`, IPC, crash dump, version header generation, benchmark toggles); `base` re-exports `include/perfetto/base` and `include/perfetto/ext/base`.
- Integration/risks/study notes: this file defines much of the repo’s low-level portability surface. Study it when tracing missing symbols or coverage gaps, because enabled features and even available classes vary significantly with GN args and OS flags.

## `sources/perfetto/src/base/android_utils.cc`
- Purpose: collects OS/device/system metadata, especially Android system properties, uname data, page/CPU/RAM counts, and a machine name.
- Important symbols: `GetAndroidProp`, `GetUtsname`, `GetSystemInfo`, `GetPerfettoMachineName`.
- Dependencies/integration/risks/study notes: relies on build flags, libc syscalls, and string/time helpers; many failures are logged and returned as empty/partial optional fields instead of hard errors. On non-Linux-like targets `SystemInfo` is intentionally sparse, and on Android property availability directly shapes output completeness.

## `sources/perfetto/src/base/base64.cc`
- Purpose: implements base64 encode/decode helpers with buffer-based and `std::string` APIs.
- Important symbols: internal encode/decode tables, `Base64Encode`, `Base64Decode`; decoder accepts both standard and URL-safe alphabets by mapping `+`/`-` and `/`/`_`.
- Dependencies/integration/risks/study notes: integrates with utility macros/checks from base headers. Semantics are permissive: missing trailing padding is accepted, but invalid characters fail with `-1`/`nullopt`; if strict RFC conformance matters, this implementation is intentionally looser.

## `sources/perfetto/src/base/base64_unittest.cc`
- Purpose: exhaustive vector-based coverage for base64 correctness and boundary handling.
- Important symbols: large `kPatterns` corpus plus `Encode`/`Decode` tests for canonical strings, random samples, truncated padding forms, and error returns.
- Dependencies/integration/risks/study notes: tests document intended decoder permissiveness (`"Zg"`, `"Zm8"`, etc. are valid). Good study file for exact API contract, especially buffer sizing and invalid-input behavior.

## `sources/perfetto/src/base/bits_unittest.cc`
- Purpose: validates bit utility helpers from `perfetto/ext/base/bits.h`.
- Important symbols: tests for `CountLeadZeros`, `CountTrailZeros`, and `AllBitsSet` across signed and unsigned widths.
- Dependencies/integration/risks/study notes: implementation is not shown, so this file mainly exposes expected edge semantics: zero input returns full bit width, and `AllBitsSet` treats signed `-1` as all bits set.

## `sources/perfetto/src/base/circular_queue_unittest.cc`
- Purpose: broad behavioral test suite for `CircularQueue`, covering growth, wraparound, iterators, reverse iterators, insertion semantics, sorting, moves, and object lifetime.
- Important symbols: tests like `InsertBeforeWithGrow`, `InsertBeforeWithGrowAfterWrap`, and `ObjectLifetime` reveal design assumptions such as monotonic abstract iterator positions and move/destroy correctness during reallocation.
- Dependencies/integration/risks/study notes: no implementation is visible, but the tests encode important invariants. In particular, iterator validity across `Grow()` and correct destructor counts are treated as contract-level behavior.

## `sources/perfetto/src/base/clock_snapshots.cc`
- Purpose: captures a vector of clock readings for trace clock synchronization.
- Important symbols: `CaptureClockSnapshots`; Linux/Android-like builds sample multiple POSIX clocks, Apple/Windows/etc. fall back to wall time masquerading as boot/monotonic, and x86_64 adds `BUILTIN_CLOCK_TSC`.
- Dependencies/integration/risks/study notes: depends on `base::time` and builtin clock proto enums. If `clock_gettime` fails, the code only logs and still emits entries, so downstream code must tolerate zero/default timestamps.

## `sources/perfetto/src/base/cpu_info.cc`
- Purpose: parses `/proc/cpuinfo` into structured `CpuInfo` records and exposes `ReadCpuInfo()`.
- Important symbols: `ParseCpuInfo`, `ReadCpuInfo`, ARM-specific keys (`CPU implementer`, `CPU part`, etc.), and feature-bit packing via `kCpuInfoFeatures`.
- Dependencies/integration/risks/study notes: parser behavior is line-format-sensitive and Linux-centric. The feature bitmask ABI is tied to allowlist ordering, and ARM64 `arm_cpuid` construction depends on partial field presence; malformed or nonstandard `/proc/cpuinfo` content will silently yield incomplete records.

## `sources/perfetto/src/base/crash_keys.cc`
- Purpose: manages a fixed global registry of crash keys and serializes them into text.
- Important symbols: `CrashKey::Register`, `CrashKey::ToString`, `SerializeCrashKeys`, `UnregisterAllCrashKeysForTesting`; global storage is `g_keys[32]` plus `g_num_keys`.
- Dependencies/integration/risks/study notes: uses relaxed atomics and never unregisters in production, so it optimizes for low-overhead crash reporting rather than strong consistency. Exceeding 32 registered keys only logs and drops additional keys.

## `sources/perfetto/src/base/ctrl_c_handler.cc`
- Purpose: installs a single process-wide Ctrl-C / termination handler across Windows and POSIX-like platforms.
- Important symbols: `InstallCtrlCHandler`, global `g_handler`, Windows console trampoline, POSIX `sigaction` setup for `SIGINT`/`SIGTERM`.
- Dependencies/integration/risks/study notes: callback execution happens from a signal/console-handler context, but the API does not enforce async-signal-safe behavior. There is only one global handler and no uninstall/reset path.

## `sources/perfetto/src/base/debug_crash_stack_trace.cc`
- Purpose: debug-only standalone crash handler that prints a stack trace on fatal signals.
- Important symbols/config: compile-time guards reject release and non-standalone builds; installs handlers for `SIGSEGV`, `SIGILL`, `SIGTRAP`, `SIGABRT`, `SIGBUS`, `SIGFPE`; uses `_Unwind_Backtrace`, optional `libbacktrace`, `dladdr`, and `__cxa_demangle`.
- Dependencies/integration/risks/study notes: integration target is diagnostic tooling, not production safety. The handler performs substantial work that is not generally async-signal-safe, so the file is intentionally constrained to debug standalone builds.

## `sources/perfetto/src/base/default_platform.cc`
- Purpose: provides default no-op implementations for platform hooks around potentially blocking syscalls.
- Important symbols: `platform::BeforeMaybeBlockingSyscall()` and `AfterMaybeBlockingSyscall()`.
- Dependencies/integration/risks/study notes: this is a stub integration point for environments with scheduler-specific logic. Its presence explains why file utilities call platform hooks even though standalone builds do nothing.

## `sources/perfetto/src/base/dynamic_string_writer.cc`
- Purpose: adds hex-buffer formatting support to `DynamicStringWriter`.
- Important symbols: `DynamicStringWriter::AppendHexString`, which prints bytes as padded lowercase hex with a configurable separator.
- Dependencies/integration/risks/study notes: behavior intentionally truncates to 64 bytes to match Linux kernel `vsnprintf` limits; callers needing full-buffer dumps must not assume this method is lossless.

## `sources/perfetto/src/base/dynamic_string_writer_unittest.cc`
- Purpose: validates formatting, padding, numeric conversion, hex emission, copy semantics, clearing, and large-buffer growth of `DynamicStringWriter`.
- Important symbols: tests around `AppendPaddedInt`, `AppendPaddedHexInt`, `AppendHexString`, `CreateStringCopy`, and `GrowsBeyondInitial`.
- Dependencies/integration/risks/study notes: this file doubles as behavioral documentation. It makes clear that the writer is expected to reuse capacity after `Clear()` and handle much larger payloads than a fixed stack buffer.

## `sources/perfetto/src/base/event_fd.cc`
- Purpose: cross-platform wakeup/event primitive abstraction backed by Windows events, Linux `eventfd`, or a nonblocking pipe fallback.
- Important symbols: `EventFd::EventFd`, `Notify`, `Clear`.
- Dependencies/integration/risks/study notes: integrates with `ScopedPlatformHandle` and `Pipe`. Semantics are deliberately level/coalescing-style rather than counting-style in some backends, and failure handling is fatal except for benign `EAGAIN`.

## `sources/perfetto/src/base/file_utils.cc`
- Purpose: large portability layer for file/handle I/O, directory walking, path splitting, permissions, file size queries, and Linux file-creation watching.
- Important symbols: `Read*`, `WriteAll*`, `CopyFileContents`, `OpenFile`, `OpenFstream`, `ListFilesRecursive`, `ListDirectories`, `Basename`, `Dirname`, `SetFilePermissions`, `GetFileSize`, and `LinuxFileWatch::WatchFileCreation`.
- Dependencies/integration/risks/study notes: this file sits on top of platform hooks, `Status`, `TaskRunner`, `WeakPtr`, and OS APIs. Notable risks: path semantics are hand-rolled and cross-platform; `LinuxFileWatch` only watches parent-dir `IN_CREATE` events, not renames/moves; permission changes are POSIX-only; several helpers mutate or depend on file offsets.

## `sources/perfetto/src/base/file_utils_unittest.cc`
- Purpose: tests path parsing helpers `Basename` and `Dirname`.
- Important symbols: direct Unix/Windows/mixed-path cases plus `BasenameAndDirnameVsLibgen` parity checks on Unix-like systems.
- Dependencies/integration/risks/study notes: visible coverage is narrow compared with `file_utils.cc`; it validates path-string behavior well, but not I/O, recursion, permission setting, or file watching.

## `sources/perfetto/src/base/flags_unittest.cc`
- Purpose: minimal verification that a compile-time Perfetto feature flag is readable both at compile time and runtime.
- Important symbols: `PERFETTO_FLAGS(TEST_READ_ONLY_FLAG)`.
- Dependencies/integration/risks/study notes: this is a smoke test for flag plumbing, not feature behavior. It confirms readonly flag exposure semantics only.

## `sources/perfetto/src/base/flat_hash_map_benchmark.cc`
- Purpose: comprehensive benchmark harness comparing Perfetto flat hash maps against STL and optional third-party hash maps under many workloads.
- Important symbols/config: STL-compat wrappers `Ours` and `OursV2`; many benchmark families for inserts/lookups/collisions/duplicates/heterogeneous lookup/erase/tombstones; optional `PERFETTO_HASH_MAP_COMPARE_ABSL` and `PERFETTO_HASH_MAP_COMPARE_THIRD_PARTY_LIBS`; external datasets from `/tmp/trace_strings` and `/tmp/tids`.
- Dependencies/integration/risks/study notes: depends on Google Benchmark and optional Abseil/Folly/Tessil. Results are sensitive to wrapper overhead, environment variables, external data availability, and build flags, so this is benchmarking infrastructure rather than production logic.

## `sources/perfetto/src/base/flat_hash_map_unittest.cc`
- Purpose: parameterized correctness/lifetime/regression tests for both `FlatHashMap` v1 and `FlatHashMapV2`.
- Important symbols: `MapSelector`, `MapProbeConfig`, probe-type suite, move-only `Key`/`Value` test types, plus tests for collisions, tombstones, iterator behavior, pointer stability, `Clear`, and rehash heuristics.
- Dependencies/integration/risks/study notes: this file reveals key design constraints: v1 supports full-table tombstone scenarios that v2 does not, existing-key insertions must not rehash, and tombstone thresholds trigger growth or compaction rehashes. Good entry point for understanding expected map semantics without reading implementation.

## `sources/perfetto/src/base/flat_set_benchmark.cc`
- Purpose: simple insert benchmark comparing `FlatSet`, `std::set`, and `std::unordered_set`.
- Important symbols/config: `GetRandData`, `BenchmarkArgs`, `BM_SetInsert`, and `BENCHMARK_FUNCTIONAL_TEST_ONLY` scaling.
- Dependencies/integration/risks/study notes: workload intentionally uses many duplicates (`kDistinctValues = 100`), so the benchmark measures a narrow insertion pattern rather than general set performance.

## `sources/perfetto/src/base/flat_set_unittest.cc`
- Purpose: validates `FlatSet` insertion, deletion, lookup, ordering, deduplication, initializer-list behavior, and randomized parity with `std::set`.
- Important symbols: `InsertAndLookup` and `GoldenTest`.
- Dependencies/integration/risks/study notes: tests make sorted iteration and duplicate suppression part of the apparent contract. No visible coverage for custom comparators or pathological large-scale behavior.

## `sources/perfetto/src/base/fnv_hash_unittest.cc`
- Purpose: tiny smoke test for FNV hash combination on `StringView`.
- Important symbols: `FnvHasher::Combine`.
- Dependencies/integration/risks/study notes: only checks that two different strings hash differently in one case; collision resistance and cross-type behavior are not exercised here.

## `sources/perfetto/src/base/getopt_compat.cc`
- Purpose: portable implementation of `getopt`/`getopt_long` with short-option chains, long options, required arguments, and GNU-style positional permutation.
- Important symbols: global state `optarg`, `optind`, `optopt`, `opterr`; internal `nextchar`; helpers `LookupLongOpt`, `LookupShortOpt`, `TokenConsumesNextArg`, `ParseOpts`; public `getopt_long` and `getopt`.
- Dependencies/integration/risks/study notes: API is intentionally stateful and non-reentrant, matching libc patterns. Supported long-option surface is narrower than GNU `getopt_long` (`flag` must be `nullptr`, only `no_argument`/`required_argument` are accepted), and parsing mutates `argv` in place during permutation.

## `sources/perfetto/src/base/getopt_compat_unittest.cc`
- Purpose: verifies `getopt_compat` behavior directly on Windows and against system `getopt` on non-Windows platforms.
- Important symbols: typed harness over `OurGetopt` and `SystemGetopt`; tests for short, long, mixed options, silent-error mode, and GNU-style positional permutation.
- Dependencies/integration/risks/study notes: this is the best spec for intended parser behavior, especially subtle cases like embedded short-option arguments and `--` handling. It also shows the portability reset differences (`optind`, `optreset`) the implementation must match.

## `sources/perfetto/src/base/http/BUILD.gn`
- Purpose: build manifest for the HTTP utility component and its tests.
- Important config: `http` depends on `base`, `unix_socket`, and exports `include/perfetto/ext/base/http`; sources are `http_server.cc` and `sha1.cc`. Unittests always include `sha1_unittest.cc`, but `http_server_unittest.cc` is excluded under Chromium because those tests cannot run in parallel.
- Integration/risks/study notes: this file shows the HTTP server is treated as low-level infrastructure layered on socket/base utilities. Test coverage differs by build environment, so Chromium configurations intentionally skip part of the runtime validation.
