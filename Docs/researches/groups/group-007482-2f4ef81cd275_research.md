## `sources/perfetto/src/android_internal/BUILD.gn`
Builds Android-only internal bridge code. `libperfetto_android_internal` is gated by `perfetto_build_with_android`, links many platform-only libs/HALs, and explicitly forbids deps on normal Perfetto headers/base/tracing targets to avoid ODR issues when two `.so`s are loaded in one process. `headers` exposes the C ABI shim headers; `lazy_library_loader` is the standalone-side dlopen helper and links `dl` off Windows. Risk/study note: this file defines the ABI and linkage boundary for all `android_internal` calls.

## `sources/perfetto/src/android_internal/atrace_hal.cc`
Implements C ABI wrappers over `android.hardware.atrace@1.0::IAtraceDevice`. Key symbols are process-global `g_atraceHal`, lazy `GetService()`, and exported `ListCategories`, `EnableCategories`, `DisableAllCategories`, `ForgetService`. It copies HAL category data into fixed-size C structs with `strlcpy` and never checks return status for enable/disable calls. Risk: global cached service is not thread-safe and status failures are silently ignored.

## `sources/perfetto/src/android_internal/atrace_hal.h`
Declares the stable C-facing shim for atrace HAL access without exposing Android or Perfetto headers. Main ABI is `TracingVendorCategory` plus exported `ListCategories`, `EnableCategories`, `DisableAllCategories`, and `ForgetService`, all with default visibility and `extern "C"`. Integration role: this is what non-platform code can dlsym/load. Risk: fixed buffer sizes constrain category names/descriptions.

## `sources/perfetto/src/android_internal/cpu_time_in_state.cc`
Bridges to `android::bpf::getUidsUpdatedCpuFreqTimes`. `GetCpuTimes` flattens returned `uid -> cluster -> freq bucket` data into `CpuTime` rows, summing per-cluster nanoseconds into `total_time_ms`, and updates `last_update_ns` through the underlying API. It truncates on caller buffer exhaustion via `size_of_arr`. Risk: partial output is silent, and precision is reduced from ns to ms.

## `sources/perfetto/src/android_internal/cpu_time_in_state.h`
Defines the small C ABI for CPU time-in-state export: `CpuTime { uid, cluster, total_time_ms }` and `GetCpuTimes`. Purpose is the same as other internal headers: keep Android internals out of higher-level callers. Study note: the ABI exposes only aggregated cluster totals, not per-frequency detail.

## `sources/perfetto/src/android_internal/health_hal.cc`
Implements battery counter reads across both AIDL and legacy HIDL health services. `HealthService g_svc`, `ResetService`, `GetBatteryCounterAidl`, and `GetBatteryCounterHidl` choose the service at runtime and normalize outputs like voltage to microvolts. It clears cached service handles on dead-object errors. Risk: singleton state is unsynchronized, and HIDL callback/result handling depends on blocking-inline callback semantics documented elsewhere.

## `sources/perfetto/src/android_internal/health_hal.h`
Exports the health shim ABI: enum `BatteryCounter` and `GetBatteryCounter`. Integration role is to let traced probes request a narrow set of battery metrics without direct HAL dependencies. Study note: the enum values are part of the cross-library ABI contract.

## `sources/perfetto/src/android_internal/incident_service.cc`
Minimal wrapper for Android incident reports. `StartIncidentReport` validates privacy policy and destination package/class, builds `AIncidentReportArgs`, hardcodes section `3026` (`system_trace` only), submits the report, and returns `err == 0`. Risk: behavior is intentionally narrow and policy values outside the two accepted constants are rejected.

## `sources/perfetto/src/android_internal/incident_service.h`
Declares exported `StartIncidentReport(const char*, const char*, int)`. It is a small ABI shim around incident report submission with no Android includes. Study note: parameter name in header is `privacy_level`, implementation uses `privacy_policy`; ABI is unaffected.

## `sources/perfetto/src/android_internal/lazy_library_loader.cc`
Provides runtime loading of `libperfetto_android_internal.so`. Non-Windows builds use `dlopen`/`dlsym`; non-Android standalone builds require env var `PERFETTO_ENABLE_ANDROID_INTERNAL_LIB=1` to opt into loading a potentially ABI-incompatible system copy. It strips namespace prefixes before symbol lookup and never unloads the library. Risk: explicit comment says standalone use is crash-prone because the library has no stable ABI.

## `sources/perfetto/src/android_internal/lazy_library_loader.h`
Declares `LazyLoadFunction` and macro `PERFETTO_LAZY_LOAD(FUNCTION, VAR_NAME)`. Purpose is to hide `reinterpret_cast` boilerplate for dynamically loaded exported C functions. Study note: the comment assumes target symbols are declared `extern "C"` and therefore unmangled.

## `sources/perfetto/src/android_internal/power_stats.cc`
Largest Android internal bridge here; abstracts legacy HAL and AIDL power stats behind `PowerStatsDataProvider`. `GetDataProvider()` chooses AIDL if declared, else HAL; exported functions forward to provider methods. HAL path supports rails and rail energy only, while AIDL path also exposes energy consumers, per-UID energy attribution, entity states, and residencies, resetting cached service on `DEAD_OBJECT`. Risks: provider selection is sticky after first call, HAL coverage is partial, and many APIs silently truncate to caller buffer size.

## `sources/perfetto/src/android_internal/power_stats.h`
Defines the exported power-stats ABI: `RailDescriptor`, `RailEnergyData`, `EnergyConsumerInfo`, `EnergyEstimationBreakdown`, `PowerEntityState`, `PowerEntityStateResidency`, constant `ALL_UIDS_FOR_CONSUMER`, and six exported getters. Integration role: stable plain-C structs shield callers from HAL/AIDL types. Study note: this header encodes the unit conventions, so consumers must respect ms and uWs fields exactly.

## `sources/perfetto/src/android_internal/statsd.cc`
Wraps statsd subscription APIs. `AddAtomSubscription` ensures binder threadpool startup before calling `AStatsManager_addSubscription`, then `RemoveAtomSubscription` and `FlushAtomSubscription` forward directly. Dependency-wise it needs binder process state plus `stats_subscription.h`. Risk: callback type is reinterpret-cast to platform API type, so ABI mismatches would be fatal.

## `sources/perfetto/src/android_internal/statsd.h`
Defines callback reason constants, `AtomCallback` signature, and exported add/remove/flush functions. Purpose is a C ABI bridge for statsd atom subscriptions. Study note: callback payload ownership/lifetime is not documented here, so callers need the underlying platform contract.

## `sources/perfetto/src/android_internal/statsd_logging.cc`
Thin wrappers around generated statslog atoms. `StatsdLogUploadEvent` writes `PERFETTO_UPLOADED`; `StatsdLogTriggerEvent` writes `PERFETTO_TRIGGER`, both carefully matching expected field order. Integration role is logging Perfetto-specific telemetry into Android statsd. Risk: atom field order is manual and must stay synchronized with generated atom definitions.

## `sources/perfetto/src/android_internal/statsd_logging.h`
Exports the two statsd logging functions and imports `src/android_stats/perfetto_atoms.h` for enum types `PerfettoStatsdAtom` and `PerfettoTriggerAtom`. This is one of the few internal headers that depends on another Perfetto header because it is just enum/type sharing, not code linkage. Study note: enums are part of the logging ABI.

## `sources/perfetto/src/android_internal/suspend_control_service.cc`
Implements wakelock stats retrieval via `ISuspendControlServiceInternal`. `MaybeGetService` blocks on `"suspend_control_internal"`, `GetKernelWakelocks` asks for total-time plus kernel-wakelock-filtered stats, fills caller structs, and resets the cached binder on dead object. Notably it writes a synthetic `"dead"` wakelock entry when the service dies. Risk: that sentinel side effect changes output even on failure and the singleton service cache is global.

## `sources/perfetto/src/android_internal/suspend_control_service.h`
Exports `KernelWakelock` and `GetKernelWakelocks`. Purpose is a plain-C ABI for suspend stats without Android headers. Study note: struct stores `bool is_kernel`, so ABI layout assumptions matter across toolchains.

## `sources/perfetto/src/android_internal/tracing_service_proxy.cc`
Bridges to Android framework tracing proxy service `"tracing.proxy"`. `NotifyTraceSessionEnded` calls `notifyTraceSessionEnded`; `ReportTrace` wraps an owned fd in `unique_fd` then `ParcelFileDescriptor`, packages `TraceReportParams`, and logs binder errors with `__android_log_print`. Integration role: handoff of produced traces into framework-managed reporting flows. Risk: both functions block on `waitForService`, which can stall callers.

## `sources/perfetto/src/android_internal/tracing_service_proxy.h`
Declares exported `NotifyTraceSessionEnded` and `ReportTrace`. This header is the C ABI consumed by code that cannot include framework tracing AIDL/binder headers. Study note: ownership transfer of `owned_trace_fd` is part of the API contract.

## `sources/perfetto/src/android_sdk/java/host_stubs/android/os/Process.java`
Host-JVM stub for `android.os.Process`. Only `myTid()` is implemented, returning `Thread.currentThread().getId()` cast to `int`. Integration role: lets SDK tests compile/run off-device while preserving the “stable per-thread int” property. Risk: JVM thread id is not Linux TID and may truncate.

## `sources/perfetto/src/android_sdk/java/host_stubs/android/system/SystemCleaner.java`
Host replacement for Android’s process-wide cleaner. Exposes a singleton `java.lang.ref.Cleaner` via `cleaner()`. This is used by `PerfettoNativeMemoryCleaner` in host tests. Study note: host support assumes JDK 9+.

## `sources/perfetto/src/android_sdk/java/host_stubs/android/util/ArraySet.java`
Host stub for Android `ArraySet`, implemented as `HashSet<E>`. Purpose is compatibility for tests that only rely on `Set` semantics, not Android’s memory/layout behavior. Risk: ordering/performance characteristics differ from real `ArraySet`.

## `sources/perfetto/src/android_sdk/java/host_stubs/android/util/Log.java`
Host logger shim mapping Android log levels to `System.err`. All methods return `0` and optionally print stack traces. Integration role: make test logging visible under JUnit. Risk: no filtering/tags semantics beyond formatted stderr output.

## `sources/perfetto/src/android_sdk/java/host_stubs/androidx/test/ext/junit/runners/AndroidJUnit4.java`
Very small host stub that extends `BlockJUnit4ClassRunner`. It exists only so Android test sources compile and run in host JUnit environments. Study note: any AndroidX runner-specific behavior is absent.

## `sources/perfetto/src/android_sdk/java/host_stubs/dalvik/annotation/optimization/CriticalNative.java`
Host stub annotation for ART’s `@CriticalNative`. It has `CLASS` retention and method target only; on host it is a no-op marker used to satisfy `javac`. Integration role ties directly to JNI signature shims in `macros.h`. Risk: host/device ABI differences are handled elsewhere, not by this annotation.

## `sources/perfetto/src/android_sdk/java/host_stubs/dalvik/annotation/optimization/FastNative.java`
Equivalent host stub for `@FastNative`. Same compile-only role as `CriticalNative`. Study note: comments explicitly connect these stubs to host JNI compatibility, not runtime optimization.

## `sources/perfetto/src/android_sdk/java/main/AndroidManifest.xml`
Manifest for the SDK library/app package `dev.perfetto.sdk`. It sets `minSdkVersion="33"` and contains an otherwise empty `<application>`. Integration role: shared manifest for both `perfetto_trace_lib` and `perfetto_trace_app`. Study note: API surface is intentionally Android 13+ only here.

## `sources/perfetto/src/android_sdk/java/main/BUILD.gn`
Builds the Java SDK library and a simple app wrapper. `perfetto_trace_lib` packages four Java sources, depends on error-prone annotations and `libperfetto_jni`, and sets Android.bp naming/jarjar configuration; `perfetto_trace_app` wraps the library with the same manifest. Risk: jarjar suffix/config implies the framework-facing artifact may have renamed packages/classes and must stay aligned with JNI registration prefixes.

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoNativeMemoryCleaner.java`
Manages native object cleanup from Java using `Cleaner`. `registerNativeAllocation` associates a Java object with a native pointer plus native free-function pointer; `FreeNativeMemoryRunnable` calls native `applyNativeFunction`; optional `AllocationStats` records alloc/free counts for tests. Integration role: all Java wrappers for native Perfetto objects rely on this to avoid explicit `close()`. Risk: cleanup is GC-timed and nondeterministic, so tests must force GC and production code must tolerate delayed frees.

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrace.java`
Primary Java SDK API. It defines event type constants, `Category` native lifecycle/registration wrapper, `Session` start/stop helper, static event factories (`instant`, `begin`, `end`, `counter`), track UUID helpers, trigger activation, and optional debug-mode checks. Integration role: user-facing facade over JNI `sdk_for_jni` tracing primitives. Risks: registration state is partly asynchronous (`sAttemptedSystemRegistration` only records attempt), `Category` mixes `volatile` fields with synchronized methods, and the method name `getAttempedSystemRegistration` contains a typo that becomes API.

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventBuilder.java`
Fluent builder for event extras, tracks, counters, flows, and proto payloads. Key mechanisms are thread-local root builder reuse, `Pool`/`RingBuffer` caches, optional debug-mode structural checks, and child builders for nested proto scopes. Integration role: fast-path object reuse above JNI/native structs to minimize per-event allocations. Risks: caches key by `String.hashCode()` and then verify equality, debug checks are disabled unless requested, and object lifetime relies on `mPendingPointers` retaining Java wrappers until emit.

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventExtra.java`
Defines Java wrappers for each native extra/proto component: `Flow`, `NamedTrack`, `CounterTrack`, `Counter`, `Arg`, `Proto`, `Field`, `FieldNested`, plus root `PerfettoTrackEventExtra`. Every wrapper owns a native pointer registered with `PerfettoNativeMemoryCleaner` and exposes only the public pointer needed by the native emission layer. Study note: separation between metadata pointer and exported extra pointer is central to the ABI between Java and JNI.

## `sources/perfetto/src/android_sdk/java/test/AndroidSelfInstrumentTestManifest.xml`
Instrumentation manifest for self-instrumenting test package `dev.perfetto.sdk.test`. Runner is `androidx.test.runner.AndroidJUnitRunner`, targeting the same package, with `minSdkVersion=33`. Integration role: used for Android.bp/tradefed self-instrumentation.

## `sources/perfetto/src/android_sdk/java/test/AndroidTestManifest.xml`
Instrumentation manifest for testing the library/app package `dev.perfetto.sdk` from test package `dev.perfetto.sdk.test`. Same runner and minSdk as the self-instrument manifest. Study note: difference from the self-instrument variant is only `android:targetPackage`.

## `sources/perfetto/src/android_sdk/java/test/BUILD.gn`
Defines Java test library/app/instrumentation test targets and a host-only proto codegen action. `perfetto_test_java_protos` runs `run_java_protoc.py` over selected proto roots and emits only a stamp because generated Java filenames vary. Integration role: wires both device instrumentation and host test environments. Risk: host tooling depends on the exact proto root list and external `protoc` path logic.

## `sources/perfetto/src/android_sdk/java/test/PerfettoAndroidSdkTest.xml`
Tradefed test config for `perfetto_trace_instrumentation_test.apk`. It installs the APK through `SuiteApkInstaller` with cleanup and runs package `dev.perfetto.sdk.test` via `AndroidJUnitTest`. Study note: this is purely execution wiring, not SDK behavior.

## `sources/perfetto/src/android_sdk/java/test/dev/perfetto/sdk/test/PerfettoTraceTest.java`
Comprehensive instrumentation/host test suite covering category registration, debug annotations, flows, named/counter tracks, proto encoding, string interning, trigger activation, and GC-driven native cleanup. It builds trace configs via generated proto classes, emits events, parses returned trace bytes, and asserts on decoded `TracePacket` contents plus native allocation stats. Integration role: executable spec for Java/JNI/native SDK behavior. Risks/study notes: tests rely heavily on interned data layout and host stubs, and `testFreeNativeMemoryWhenJavaObjectGCed` is intentionally GC-sensitive.

## `sources/perfetto/src/android_sdk/jni/BUILD.gn`
Builds JNI source sets and two shared libraries: normal and framework-jarjar’d. Host builds add JDK include paths, a stub `<android/log.h>`, and a large set of warning suppressions; framework variant defines `PERFETTO_JNI_JARJAR_PREFIX=com/android/internal/`. Integration role: this is the ABI bridge from Java SDK classes into `perfetto_sdk_for_jni` and `libperfetto_c`. Risk: host/device code paths diverge via include paths, compile flags, and prefix macro.

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoNativeMemoryCleaner.cc`
Registers the single native used by `PerfettoNativeMemoryCleaner`: `applyNativeFunction(long freeFunction, long ptr)`. It converts both longs back to pointers/function pointers and invokes the free function, then registers that method against the possibly jarjar’d class name. Risk: correctness depends on function-pointer roundtripping through `jlong` and matching native deleter signatures.

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoNativeMemoryCleaner.h`
Header only declares `register_dev_perfetto_sdk_PerfettoNativeMemoryCleaner(JNIEnv*)`. Integration role is JNI registration plumbing from `JNI_OnLoad`. No logic, but this declaration is part of the small internal registration API.

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrace.cc`
Implements JNI for high-level tracing operations and `Category` methods, plus `JNI_OnLoad`. It forwards to `sdk_for_jni` helpers, converts Java strings/arrays, starts/stops sessions, and registers natives for `PerfettoTrace`, nested `Category`, extra wrappers, and memory cleaner. Risks: `native_start_session` reserves but never resizes `std::vector<uint8_t>` before `GetByteArrayRegion`, which makes `data.data()` invalid for writes; session pointer conversion is also manual and must stay width-safe.

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrackEventExtra.cc`
Large JNI implementation for all event-extra wrapper classes. Core logic includes `StringBuffer`, a thread-local UTF-16 to 8-bit conversion/cache optimized for short strings, and JNI setters that mutate native high-level Perfetto structs before `trace_event()` emits and resets the buffer. Integration role: this file is the performance-critical marshalling layer between Java builder objects and native SDK structs. Risks: non-ASCII characters are lossy-mapped to `?`, string lifetimes rely on thread-local buffers surviving until emit, and host/device ABI shims must match annotation preprocessing.

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrackEventExtra.h`
Declares `register_dev_perfetto_sdk_PerfettoTrackEventExtra(JNIEnv*)`. It is just registration plumbing for the many JNI method tables implemented in the `.cc`. Study note: changes in Java nested class names must stay synchronized with the registration strings there.

## `sources/perfetto/src/android_sdk/jni/host_stubs/android/log.h`
Host shim for Android `liblog`. It defines `android_LogPriority`, `__android_log_print`, `__android_log_write`, and `__android_log_assert`, all routed to `stderr`, aborting on fatal priority. Integration role: required by JNI/nativehelper code when building host tests without real liblog. Risk: semantics are intentionally simplified.

## `sources/perfetto/src/android_sdk/jni/macros.h`
Centralizes JNI ABI compatibility macros. `PERFETTO_JNI_HOST_PARAMS` expands to nothing on Android but to `JNIEnv*, jclass` on host; `TO_MAYBE_JAR_JAR_CLASS_NAME` prepends validated `PERFETTO_JNI_JARJAR_PREFIX`; `LOG_ALWAYS_FATAL_IF` falls back to `__android_log_assert`. Study note: this file is the key to matching `@CriticalNative`/host-preprocessed signatures and jarjar class renaming.

## `sources/perfetto/src/android_sdk/nativehelper/BUILD.gn`
Packages copied `libnativehelper` headers as a `source_set("nativehelper")`. No compilation logic beyond surfacing the header-only support files. Integration role: dependency for JNI code that wants AOSP-style helper utilities in standalone builds.

## `sources/perfetto/src/android_sdk/nativehelper/JNIHelp.h`
Copied AOSP JNI helper collection. Important pieces are `jniRegisterNativeMethods`, exception construction/logging helpers, `ExpandableString`, stack-trace extraction, and cross-platform error-string support; it depends on `<android/log.h>`. Integration role: all JNI registration in this subset uses it. Risk: this is a large vendored utility surface, so local behavior changes from upstream may be hard to track.

## `sources/perfetto/src/android_sdk/nativehelper/nativehelper_utils.h`
Small utility header defining `DISALLOW_COPY_AND_ASSIGN` and a simple `jniThrowNullPointerException`. Purpose is support code for other copied scoped helper wrappers. Study note: it intentionally duplicates only a tiny subset needed by the local headers.

## `sources/perfetto/src/android_sdk/nativehelper/scoped_local_frame.h`
RAII wrapper over `PushLocalFrame(128)` / `PopLocalFrame(nullptr)`. Integration role: bounded JNI local reference management for callers that need it. Risk: frame size is fixed at 128.

## `sources/perfetto/src/android_sdk/nativehelper/scoped_local_ref.h`
Template RAII holder for JNI local references with move support, `reset`, and `release`. It underpins convenience helpers in `utils.h`. Study note: copy is disabled, so APIs expect explicit ownership transfer.

## `sources/perfetto/src/android_sdk/nativehelper/scoped_primitive_array.h`
Provides many scoped wrappers for primitive Java arrays: RO, RW, and critical variants. It mixes small-buffer stack copies for RO arrays with direct JNI element access for larger or RW paths. Integration role: general JNI ergonomics layer, though not visibly used in the provided Perfetto JNI sources. Risk: critical-array wrappers inherit JVM restrictions around `GetPrimitiveArrayCritical`.

## `sources/perfetto/src/android_sdk/nativehelper/scoped_string_chars.h`
RAII wrapper around `GetStringChars`/`ReleaseStringChars` for UTF-16 `jstring` access, throwing `NullPointerException` on null input. Purpose is safe JNI string handling for code that needs UTF-16. Study note: unlike the Perfetto-specific `StringBuffer`, this preserves UTF-16 data.

## `sources/perfetto/src/android_sdk/nativehelper/scoped_utf_chars.h`
RAII wrapper around `GetStringUTFChars` with move support and null checking. It is used via macros like `GET_UTF_OR_RETURN` in JNI entrypoints. Risk: `size()` calls `strlen` on the JNI UTF buffer, so embedded NUL semantics follow modified UTF-8 handling, not arbitrary byte arrays.

## `sources/perfetto/src/android_sdk/nativehelper/utils.h`
Public-facing JNI convenience macros/utilities layered atop the scoped wrappers. Key items are `JniDefaultValue`, `GET_UTF_OR_RETURN`, and `CREATE_UTF_OR_RETURN`, which standardize early-return-on-exception patterns in JNI code. Integration role: heavily used by the Perfetto JNI layer for compact error handling. Study note: these macros hide control flow and depend on GNU statement-expression extensions.
