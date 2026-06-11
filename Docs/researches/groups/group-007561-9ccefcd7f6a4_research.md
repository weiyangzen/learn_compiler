## `sources/perfetto/test/cmdline_integrationtest.cc`
Purpose: end-to-end GTest coverage for the `perfetto` and `trigger_perfetto` command-line binaries, especially config parsing, trigger flows, clone/snapshot/bugreport paths, and file overwrite behavior. Important symbols: `PerfettoCmdlineTest`, `ExecPerfetto`, `ExecTrigger`, `RunBugreportTest`, `CreateTraceConfigForTest`, `CreateTraceConfigForBugreportTest`, `RandomTraceFileName`, and helpers that parse `protos::gen::Trace` and inspect trigger/config packets. Dependencies: `TestHelper`, fake producer plumbing, `Exec`, bugreport-path helpers, trigger/config/trace protos, and bytecode filtering. Integration role: this is the main behavioral spec for CLI-to-service interaction and trace file semantics. Risks/study notes: tests rely on process/thread timing, file polling, stderr substrings, and the rule that no new `Exec` objects may be created after starting the service because post-fork deadlock is a known hazard.

## `sources/perfetto/test/configs/BUILD.gn`
Purpose: GN action that compiles text `.cfg` test configs into protobuf payloads via `protoc_helper.py encode`. Important configuration: `action_foreach("configs")`, `protoc_target`, per-source output as `$root_out_dir/{{source_file_part}}.protobuf`, and host-specific `protoc` path resolution with optional `.exe`. Dependencies: `../../protos/perfetto/trace:non_minimal_source_set`, host `protoc`, and the helper script. Integration role: build-time bridge from human-readable trace configs to binary fixtures used by tests/tools. Risk/study note: the listed `sources` are only the configs encoded by this target; several visible config files in this prompt are not listed here, so they may be used differently or not emitted by this target.

## `sources/perfetto/test/configs/android_log.cfg`
Purpose: long-running Android trace focused on logcat plus scheduler/process context. Important config: two buffers, `android.log` routed to buffer 1 with multiple `log_ids`, `linux.ftrace` and `linux.process_stats` on buffer 0, `write_into_file: true`, `duration_ms: 3600000`. Dependencies: Android log datasource and Linux probe datasources. Integration role: example/test config for mixed userspace/kernel observability. Risk/study note: one-hour duration and file-writing mode assume persistent tracing rather than short CTS-style sessions.

## `sources/perfetto/test/configs/android_syshealth.cfg`
Purpose: large “system health” Android config for broad performance diagnosis. Important config: five ring buffers with dedicated roles, `track_event`, `linux.process_stats`, `linux.sys_stats`, `linux.system_info`, `frametimeline`, `android.power`, `android.log`, packages/system properties, extensive `linux.ftrace` + atrace categories/apps, `android.statsd`, wakelocks, periodic file flushing, `incremental_state_config`. Dependencies: many Android-only producers plus ftrace and statsd support. Integration role: near-production preset for rich device profiling. Risks/study notes: high overhead potential, large file/buffer sizes, Android-only data sources, and symbolization/atrace requirements make it environment-sensitive.

## `sources/perfetto/test/configs/atrace.cfg`
Purpose: compact atrace-oriented config layered on `linux.ftrace`. Important config: one ring buffer, many `atrace_categories`, one specific `atrace_apps` target, small kernel buffer/drain settings, `duration_ms: 10000`. Dependencies: atrace support exposed through the ftrace datasource. Integration role: exercises atrace category/app selection rather than raw kernel events. Risk/study note: category availability is device/build dependent.

## `sources/perfetto/test/configs/background.cfg`
Purpose: trigger-based background trace template. Important config: two ring buffers, ftrace on buffer 0, android log on buffer 1, `trigger_config` with one named trigger, `STOP_TRACING`, and long `trigger_timeout_ms`. Dependencies: trigger handling plus Android log/ftrace producers. Integration role: example of “arm trace now, stop later on trigger.” Risk/study note: no `duration_ms`; lifetime is governed by trigger logic and timeout.

## `sources/perfetto/test/configs/bad_config.cfg`
Purpose: intentionally invalid/rejected config for negative-path testing. Important config: minimal ftrace trace with `START_TRACING` trigger and extremely large `trigger_timeout_ms: 900000000`. Dependencies: service-side config validation. Integration role: fixture for tests that need service rejection behavior rather than successful tracing. Risk/study note: comments state rejection is the intended outcome.

## `sources/perfetto/test/configs/bugreport.cfg`
Purpose: bugreport-eligible trace preset. Important config: `bugreport_score: 100`, 10-minute duration, ring buffer, selected scheduler/power ftrace events, and `linux.process_stats`. Dependencies: bugreport save/clone plumbing and standard probes. Integration role: baseline for bugreport trace capture workflows. Risk/study note: no explicit file-writing settings; bugreport collection behavior depends on CLI/service bugreport paths.

## `sources/perfetto/test/configs/camera.cfg`
Purpose: Android camera performance config combining scheduler, LMK, atrace, and memory signals. Important config: single large ring buffer, focused ftrace events, `atrace_apps: "com.google.android.GoogleCamera"` and `"lmkd"`, atrace categories `camera/am/ss`, plus `linux.process_stats`. Dependencies: Android app atrace support and kernel tracepoints. Integration role: workload-specific preset for camera debugging. Risk/study note: comments document analysis intent well; portability is limited by app/package and kernel event availability.

## `sources/perfetto/test/configs/client_api.cfg`
Purpose: minimal sample config for `test/client_api_example.cc`. Important config: one 1 MB ring buffer and a custom datasource name `com.example.mytrace` carrying `gpu_counter_config` with counter IDs and period. Dependencies: a matching custom producer implementation. Integration role: API example fixture rather than generic Perfetto tracing. Risk/study note: unusable without the example producer understanding `com.example.mytrace`.

## `sources/perfetto/test/configs/ftrace.cfg`
Purpose: broad, heavy ftrace tracing preset plus process/inode/metatrace coverage. Important config: 64 MB ring buffer, very large event allowlist, `linux.inode_file_map` scan mapping, `perfetto.metatrace`, explicit producer SHM sizing, 10-second duration. Dependencies: traced probes, inode scan support, metatrace producer, and many kernel tracepoints. Integration role: comprehensive kernel/userspace correlation config. Risks/study notes: high verbosity/overhead, strong kernel-version dependence, and large scan scope under `/data`.

## `sources/perfetto/test/configs/ftrace_largebuffer.cfg`
Purpose: long-duration write-into-file ftrace config sized for sustained capture. Important config: 16 MB ring buffer, selected scheduler/power/workqueue events, explicit producer SHM size, two-hour duration, 4 GB max file, 500 ms file write period. Dependencies: traced probes and file-writing session support. Integration role: stress/soak style tracing preset. Risk/study note: storage consumption can be very large.

## `sources/perfetto/test/configs/ftrace_with_filter.cfg`
Purpose: ftrace config with a trace-level bytecode filter. Important config: scheduler/process ftrace events, `linux.process_stats`, and `trace_filter.bytecode` comment-described as allowing only `sched_switch`. Dependencies: service-side filter bytecode execution. Integration role: fixture for testing packet filtering beyond datasource selection. Risk/study note: raw bytecode is opaque and fragile without generator context.

## `sources/perfetto/test/configs/ftrace_with_ksyms.cfg`
Purpose: ftrace config explicitly testing kernel symbolization. Important config: `perfetto.metatrace` first, `symbolize_ksyms: true`, selected `kmem`, `sched_blocked_reason`, and workqueue events, plus `linux.process_stats`. Dependencies: kernel symbol access and metatrace support. Integration role: fixture for verifying `ksyms` parsing/recording. Risk/study note: comments show ordering matters because early symbol-parse metatrace events are expected.

## `sources/perfetto/test/configs/heapprofd.cfg`
Purpose: native heap profiling config for Android `heapprofd`. Important config: two ring buffers, datasource `android.heapprofd`, `sampling_interval_bytes: 1`, target `process_cmdline: "adbd"`, and continuous dump settings. Dependencies: Android heapprofd producer and target process permissions. Integration role: example/test heap-profiler config. Risk/study note: sampling every byte is extremely expensive and suitable only for controlled testing.

## `sources/perfetto/test/configs/java_hprof.cfg`
Purpose: Java heap dump config. Important config: one large ring buffer, datasource `android.java_hprof` targeting `com.google.android.inputmethod.latin`, 60-second duration, `write_into_file: true`. Dependencies: Java hprof producer support in ART/Perfetto integration. Integration role: sample/config fixture for heap graph dumps. Risk/study note: JVM/ART dump stability is environment-sensitive and can be intrusive.

## `sources/perfetto/test/configs/long_trace.cfg`
Purpose: documented example for long-running periodic file flushing. Important config: `write_into_file`, 30-minute duration, `file_write_period_ms: 2500`, `flush_period_ms: 20000`, 32 MB ring buffer, scheduler/power ftrace, and `linux.process_stats`. Dependencies: traced probes and streaming-to-file session semantics. Integration role: canonical long-trace pattern. Study note: comments explain buffer sizing rationale and why periodic flush reduces need for full-sort import.

## `sources/perfetto/test/configs/qnx_probes.cfg`
Purpose: QNX kernel tracing config. Important config: one discard buffer and datasource `qnx.kernel` with `qnx_config` knobs for kernel buffers, wide events, parser cache sizing, and trace-header buffer sizing. Dependencies: QNX-specific build/probe support. Integration role: non-Linux portability fixture. Risk/study note: only meaningful with the external `trace_qnx_probes` environment cited in comments.

## `sources/perfetto/test/configs/rss_stat.cfg`
Purpose: small config to exercise throttled RSS-stat tracing. Important config: 512 KB discard buffer, `linux.ftrace` with `sched_switch`, `kmem/rss_stat`, and `throttle_rss_stat: true`, 10-second duration. Dependencies: kernel `rss_stat` tracepoint support. Integration role: focused fixture for RSS-stat behavior. Risk/study note: no separate process-stats datasource, so interpretation stays event-centric.

## `sources/perfetto/test/configs/scheduling.cfg`
Purpose: simple scheduler trace preset. Important config: one discard buffer shared by `linux.ftrace` and `linux.process_stats`, core scheduling/process lifecycle events, 10-second duration. Dependencies: standard Linux probes. Integration role: minimal, readable scheduling example. Study note: comments make this a good onboarding config for event-to-process-resolution relationships.

## `sources/perfetto/test/configs/scm.cfg`
Purpose: narrow config for SCM tracepoints. Important config: one ring buffer, `linux.ftrace` with `scm/scm_call_start` and `scm/scm_call_end`, 10-second duration. Dependencies: kernel exposing those SCM tracepoints. Integration role: specialized fixture for secure monitor call tracing. Risk/study note: very platform-specific.

## `sources/perfetto/test/configs/snapshot.cfg`
Purpose: trigger-stop trace session configured to use clone-snapshot if supported. Important config: `unique_session_name: "test_snap"`, normal ftrace/process_stats collection, `trigger_config.use_clone_snapshot_if_available: true`, named trigger `xxx`, zero stop delay. Dependencies: trigger activation and clone-snapshot implementation. Integration role: example for snapshot-capable triggered sessions. Risk/study note: behavior differs depending on platform support for clone snapshots.

## `sources/perfetto/test/configs/statsd.cfg`
Purpose: Android statsd tracing config. Important config: one ring buffer, datasource `android.statsd`, one push atom and one periodic pull atom config, 10-second duration. Dependencies: Android statsd producer and atom availability. Integration role: fixture for statsd-backed tracing. Risk/study note: atom IDs/package permissions are Android-version dependent.

## `sources/perfetto/test/configs/summary.cfg`
Purpose: tiny config meant to align with `perfetto_log.proto` event summaries. Important config: one ring buffer, `linux.ftrace` with only `sched_switch`, `cpu_frequency`, `cpu_idle`, plus `linux.process_stats` and explicit producer name `perfetto.traced_probes`. Dependencies: standard probes. Integration role: likely summary/log-oriented test fixture. Study note: comments indicate external coupling to proto event expectations.

## `sources/perfetto/test/configs/sys_stats.cfg`
Purpose: example config for polling system counters alongside basic trace events. Important config: two ring buffers, `linux.ftrace`, `linux.process_stats` with 10 ms polling, and `linux.sys_stats` with many meminfo/vmstat/stat counters at 100 ms cadence. Dependencies: sys_stats probe support and kernel procfs/sysfs availability. Integration role: mixed event + counter tracing example. Risk/study note: aggressive polling can add overhead.

## `sources/perfetto/test/configs/thermal.cfg`
Purpose: thermal tracing preset. Important config: two discard buffers, `linux.ftrace` with thermal tracepoints and modest kernel buffer/drain settings, 10-second duration. Dependencies: thermal tracepoints in kernel. Integration role: narrow hardware-health tracing config. Risk/study note: missing `target_buffer` means default buffer routing is relied on.

## `sources/perfetto/test/configs/traced_perf.cfg`
Purpose: perf sampling config combined with process stats. Important config: 10 MB ring buffer, datasource `linux.perf` with `all_cpus` and `sampling_frequency: 10`, plus `linux.process_stats` polling every 100 ms, 60-second duration. Dependencies: traced_perf / perf_event permissions and process stats support. Integration role: baseline perf sampling preset. Risk/study note: system-wide perf availability is kernel/SELinux dependent.

## `sources/perfetto/test/cts/AndroidTest.xml`
Purpose: Tradefed/CTS module definition for native Perfetto CTS tests. Important configuration: installs several test APKs, pushes `CtsPerfettoTestCases`, enables `persist.traced_perf.enable`, pushes and invokes `perfetto_device_preparer.sh`, runs GTest from `/data/local/tmp` with 180 s timeout. Dependencies: Tradefed target preparers, device shell access, packaged APK/native binaries. Integration role: orchestration layer for running device-side CTS coverage. Risk/study note: environment setup is split across multiple preparers, so failures can come from packaging or device state before the test binary even runs.

## `sources/perfetto/test/cts/BUILD.gn`
Purpose: GN targets for CTS-native test dependencies. Important configuration: `assert(is_android)`, `perfetto_cts_deps` static library with core CTS sources and protocol/test deps, plus `perfetto_cts_jni_deps` for JNI-side helpers. Dependencies: Perfetto client libs, test helper, gtest/gmock, profiling/config protos, filter bytecode generator. Integration role: build graph root for Android CTS native tests. Study note: `complete_static_lib = true` suggests these are aggregation libraries for downstream test binaries/APKs.

## `sources/perfetto/test/cts/art_module/AndroidTest.xml`
Purpose: specialized CTS module config for ART-related Perfetto tests. Important configuration: similar APK/preparer setup as the main CTS module, but pushes `CtsHeapprofdJavaCtsTest`, declares `mainline-param` for ART, and adds module controllers for ART Mainline presence and SDK 31+. Dependencies: Tradefed mainline module controllers and ART-updatable devices. Integration role: gates Java heap/ART profiling tests to compatible devices. Risk/study note: runtime depends both on Android version and presence of specific ART package names.

## `sources/perfetto/test/cts/art_module/heapprofd_java_test_cts.cc`
Purpose: CTS coverage for ART/Java heap profiling and OOM-triggered heap dumps. Important symbols: `SupportsOomHeapDump`, `ProfileHeapGraphRuntime`, `TriggerOomHeapDump`, `AssertGraphPresent`, `AssertNoProfileContents`, and tests across debuggable/profileable/release apps plus PID targeting. Dependencies: `TestHelper`, Android app-control utilities, JavaHprof config proto, heap graph/profile protos, and shared heapprofd helper conventions. Integration role: validates ART’s Java heap dump integration with Perfetto under different app visibility rules. Risks/study notes: tests are timing-sensitive (`sleep(1)`/`sleep(500ms)`), and user-build behavior intentionally expects empty profile content for disallowed apps.

## `sources/perfetto/test/cts/device_feature_test_cts.cc`
Purpose: CTS guardrail for an infrastructure assumption in `atrace.rc`. Important symbol: single test asserting `_SC_NPROCESSORS_CONF <= 24`. Dependencies: libc `sysconf`. Integration role: catches device feature drift that would break buffer-clearing logic outside this test tree. Risk/study note: this is policy/compatibility validation, not tracing functionality.

## `sources/perfetto/test/cts/heapprofd_test_cts.cc`
Purpose: CTS tests for native heap profiling permissions and visibility. Important symbols: sampling constants, `SKIP_WITH_NATIVE_BRIDGE`, runtime/startup tests for debuggable/profileable/release/nonprofileable apps, and platform-process profiling of `traced_probes`. Dependencies: `ProfileRuntime/ProfileStartup` and assertion helpers from `heapprofd_test_helper.h`, Android app utilities, `HeapprofdConfig` and `ProcessStatsConfig` protos. Integration role: behavioral spec for who may be profiled and what data should be visible on user vs non-user builds. Risks/study notes: explicitly skips native-bridge cases because unwind stacks are unreliable there; tests depend on fixed allocation size matching the app JNI code.

## `sources/perfetto/test/cts/heapprofd_test_helper.cc`
Purpose: shared CTS helper implementation for native and Java heap profiling tests. Important symbols: `ContentProviderReader`, `WaitForAppAllocationCycle`, `RandomSessionName`, `ProfileRuntime`, `ProfileStartup`, `AssertExpectedMallocsPresent`, `AssertHasSampledAllocs`, `AssertNoProfileContents`, `RunningWithNativeBridge`. Dependencies: `TestHelper`, Android property/app-control helpers, `HeapprofdConfig`, `TmpDirTree`, and trace profile protos. Integration role: encapsulates test orchestration and trace inspection logic so multiple CTS suites share identical profiling mechanics. Risks/study notes: synchronization relies on file-based progress reporting via a content provider; helper assumes app external storage and shell `content read` availability.

## `sources/perfetto/test/cts/heapprofd_test_helper.h`
Purpose: declarations for shared heapprofd CTS utilities. Important API: profile-startup/runtime helpers, trace-content assertions, random session naming, and native-bridge detection. Dependencies: trace packet generated headers. Integration role: contracts used by both malloc and ART heap tests. Study note: default parameter `enable_extra_guardrails = false` is only surfaced on startup profiling.

## `sources/perfetto/test/cts/perfetto_device_preparer.sh`
Purpose: pre/post test device-state fixer for automotive devices. Important logic: accepts only `setup|teardown`, no-ops on non-automotive builds, saves/restores `persist.traced.enable` through `/data/local/tests/persist.traced.enable.saved`. Dependencies: `getprop`, `setprop`, shell/file permissions. Integration role: ensures tracing is enabled temporarily where platform defaults differ. Risk/study note: typo in comment (`tead-down`) is harmless; the script intentionally mutates global device state.

## `sources/perfetto/test/cts/producer/AndroidManifest.xml`
Purpose: manifest for the CTS producer app that hosts fake producers in an activity, normal service, and isolated service. Important config: `FOREGROUND_SERVICE` permission, exported launcher activity, one standard service, one `isolatedProcess` service. Dependencies: corresponding Java classes and JNI library. Integration role: supplies producer processes with distinct Android process/security models for CTS consumer/producer integration tests. Risk/study note: service export defaults are not declared; test launch relies on in-app activity startup.

## `sources/perfetto/test/cts/producer/jni/fake_producer_jni.cc`
Purpose: JNI bridge that instantiates `FakeProducer` instances inside app/activity/service processes. Important symbols: global mutex and task-runner pointers, `ListenAndRespond`, and six JNI entry points for setup/quit across activity/service/isolated service. Dependencies: `MaybeLockFreeTaskRunner`, `FakeProducer`, producer socket discovery. Integration role: gives Java app components a native Perfetto producer loop without duplicating logic per process type. Risks/study notes: lifetime is coordinated through raw pointers guarded by a mutex; lock handoff via posted task is subtle but prevents duplicate producer creation.

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerActivity.java`
Purpose: launcher activity that starts producer services and a producer in the activity process. Important logic: creates notification channels, starts foreground/non-foreground services, loads `perfettocts_jni`, and spawns a thread to call `setupProducer`; `onDestroy` calls `quitTaskRunner`. Dependencies: JNI methods and the two service classes. Integration role: bootstraps all producer process variants for CTS coverage. Risk/study note: repeated resumes could request service starts again, though native side guards duplicate producers.

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerIsolatedService.java`
Purpose: isolated-process producer host. Important logic: loads JNI library in `onCreate`, spawns a thread to `setupProducer`, returns `START_STICKY`, and quits native runner on destroy. Dependencies: JNI bridge and isolated-process manifest declaration. Integration role: exercises producer behavior from a sandboxed isolated process. Risk/study note: no foreground mode, matching Android isolated-service constraints.

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerService.java`
Purpose: foreground-service producer host. Important logic: creates a notification and calls `startForeground`, loads JNI, starts producer thread, returns `START_STICKY`, and quits on destroy. Dependencies: notification channel created by `ProducerActivity`, JNI bridge, app resources (`R.mipmap.ic_launcher`). Integration role: tests producer registration from a long-lived foreground service process. Risk/study note: assumes the channel `"service"` already exists when service starts.

## `sources/perfetto/test/cts/producer_to_consumer_integrationtest_cts.cc`
Purpose: CTS end-to-end validation that a consumer can trace events from app-hosted fake producers in activity/service/isolated-service processes. Important symbols: `PerfettoCtsTest::TestMockProducer`, deterministic random seed/event count, and three tests differing only by producer datasource name. Dependencies: Android app startup/process-wait helpers, `TestHelper`, `FakeProducer` test config fields. Integration role: verifies registration, delivery, and deterministic payload ordering across Android component boundaries. Risks/study notes: skips watch devices entirely; asserts packet count equals event count, so extra service packets would break expectations.

## `sources/perfetto/test/cts/reporter/AndroidTest.xml`
Purpose: Tradefed config for the Perfetto reporter CTS module. Important configuration: installs only `CtsPerfettoReporterApp.apk`, clears app data before and after tests, pushes `CtsPerfettoReporterTestCases`, 40 s native timeout. Dependencies: reporter app packaging and native test binary. Integration role: isolates trace-report-service delivery tests. Study note: explicit `pm clear` works around Tradefed reinstall behavior so persisted reported traces do not pollute later runs.

## `sources/perfetto/test/cts/reporter/app/AndroidManifest.xml`
Purpose: manifest for the CTS trace-report receiver app. Important config: package `android.perfetto.cts.reporter`, `DUMP` and `PACKAGE_USAGE_STATS` permissions, service `PerfettoReportService` bound with `android.permission.BIND_TRACE_REPORT_SERVICE`. Dependencies: Android framework trace reporting. Integration role: destination app for `android_report_config` uploads. Risk/study note: the service is only meaningful when the framework invokes it.

## `sources/perfetto/test/cts/reporter/app/src/android/perfetto/cts/reporter/PerfettoReportService.java`
Purpose: concrete `TraceReportService` implementation that persists incoming trace payloads. Important logic: names output file by `args.getUuid()`, creates it under external files dir, reads all bytes from `args.getFd()`, writes them to disk, throws `IllegalStateException` on failure. Dependencies: Android tracing framework `TraceReportService` and app external storage. Integration role: observable sink used by CTS to confirm report delivery and content. Risk/study note: `readAllBytes()` materializes the whole trace in memory; acceptable for tests but not scalable.

## `sources/perfetto/test/cts/reporter/reporter_test_cts.cc`
Purpose: CTS end-to-end test of framework trace reporting to an app service. Important symbols: builds a tiny trace with fake producer, disables builtin extras to minimize size, sets explicit trace UUID, configures `android_report_config` with package/class and testing pipe mode, runs CLI `perfetto --upload`, then polls reporter external storage for the UUID-named file. Dependencies: `TestHelper`, fake producer, `Exec("perfetto", ...)`, UUID helper, reporter app manifest/service. Integration role: validates the upload/report path across CLI, framework, service, and on-disk receipt. Risk/study note: polling and external-storage path hardcoding make this timing- and environment-sensitive.

## `sources/perfetto/test/cts/test_apps/AndroidManifest_debuggable.xml`
Purpose: debuggable test app manifest used by profiling CTS cases. Important config: `android:debuggable="true"` and `android:vmSafeMode="true"` to reduce JIT/fork deadlock risk, aliases for several activities under the debuggable package namespace, exported `FileContentProvider`. Dependencies: shared activity/provider classes in the test app source set. Integration role: target app with maximal profiling visibility and controlled ART behavior. Study note: comments explain why disabling JIT matters specifically for Java heap dump reliability.

## `sources/perfetto/test/cts/test_apps/AndroidManifest_nonprofileable.xml`
Purpose: manifest for an app that explicitly disables shell profileability. Important config: `<profileable android:shell="true" android:enabled="false"/>`, activity aliases, exported `FileContentProvider`. Dependencies: shared activity/provider implementations. Integration role: negative-permission target for heapprofd/traced_perf CTS tests. Study note: behavior differences on user vs non-user builds are asserted by tests.

## `sources/perfetto/test/cts/test_apps/AndroidManifest_profileable.xml`
Purpose: manifest for a shell-profileable test app. Important config: `<profileable android:shell="true"/>`, activity aliases including Java OOM activity, exported `FileContentProvider`. Dependencies: shared app classes. Integration role: positive-permission target distinct from fully debuggable apps. Risk/study note: this is the middle ground used to validate profileability without full debuggability.

## `sources/perfetto/test/cts/test_apps/AndroidManifest_release.xml`
Purpose: manifest for a normal release-style app with no debug/profileable flags. Important config: activity aliases and exported `FileContentProvider`, but no `debuggable` or `profileable` declarations. Dependencies: shared app classes. Integration role: baseline negative target for permission-sensitive profiling tests. Study note: CTS expects reduced or empty data on user builds for this package.

## `sources/perfetto/test/cts/test_apps/jni/target.cc`
Purpose: JNI native workload generator for CTS test apps. Important symbols: `kIndividualAllocSz = 4153`, `ReportCycle`, endless `perfetto_test_allocations`, endless `perfetto_busy_wait`, and JNI exports for `MainActivity` and `BusyWaitActivity`. Dependencies: libc allocation/sleep, file I/O, and Java native method bindings. Integration role: deterministic native allocation and CPU-busy workloads for heapprofd and perf sampling tests. Risks/study notes: loops are intentionally non-terminating, and allocation/report-cycle constants must stay in sync with CTS expectations.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/BusyWaitActivity.java`
Purpose: activity that starts a native busy-spin thread. Important logic: loads `perfettocts_native` and spawns a thread calling `runNativeBusyWait()`. Dependencies: JNI implementation in `target.cc`. Integration role: user-space workload for `linux.perf` sampling tests. Risk/study note: intentionally consumes CPU until process termination.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/FileContentProvider.java`
Purpose: minimal content provider exposing files from the app external files dir. Important logic: only `openFile` is implemented; it maps `uri.getPath()` into `getExternalFilesDir(null)` and opens a `ParcelFileDescriptor`. Dependencies: Android content-provider plumbing and external storage. Integration role: lets CTS shell-side helpers read app progress files without private-data access. Risks/study notes: no path sanitization beyond simple path join is visible here; acceptable for test-only exported providers but worth noting.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaAllocActivity.java`
Purpose: Java allocation workload for ART heap dump/profiling tests. Important symbols: static `TreeMap`, `runAllocationLoop`, `reportCycle`, and `CYCLE_REPORT_PATH`. Dependencies: external files dir, `Scanner`, `FileWriter`, `Files.move(...ATOMIC_MOVE)`. Integration role: continuously allocates many short-lived Java objects and publishes progress for CTS synchronization. Risks/study notes: uses raw `TreeMap` without generics; atomic rename mirrors the native app’s progress-reporting pattern.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaOomActivity.java`
Purpose: Java workload that intentionally triggers `OutOfMemoryError`. Important logic: waits 500 ms to reduce fork/lock hazards, allocates `new byte[Integer.MAX_VALUE]`, touches the array to avoid optimizer removal, swallows `OutOfMemoryError`. Dependencies: ART behavior and Android logging. Integration role: drives the OOM-triggered Java heap dump path. Risk/study note: comments explicitly document the known fork-with-multithreaded-process fragility being worked around.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/MainActivity.java`
Purpose: activity that starts the native malloc allocation loop. Important logic: loads `perfettocts_native`, computes the external-file progress path, and calls `runNative` on a background thread. Dependencies: JNI `target.cc`. Integration role: workload generator for native heapprofd CTS tests. Study note: progress-file contract must match helper polling in `heapprofd_test_helper.cc`.

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/NoopActivity.java`
Purpose: trivial activity used where tests only need the app process alive and initialized. Important symbol: empty `onCreate`. Dependencies: none beyond Android activity base class. Integration role: low-noise target for Java heap graph dumps or process-start synchronization. Study note: useful control case when workload generation is unnecessary.

## `sources/perfetto/test/cts/traced_perf_test_cts.cc`
Purpose: CTS validation for `linux.perf` sampling permissions and kernel/user stack visibility. Important symbols: `HasPerfLsmHooks`, local `RandomSessionName`, `CollectTrace`, `ProfileSystemWide`, `AssertHasSampledStacksForPid`, `AssertNoStacksForPid`, and tests for app types, platform process, and kernel callstack symbolization. Dependencies: Android app-control helpers, perf/profiling protos, `TestHelper`, and interned-data/perf-sample trace packets. Integration role: end-to-end policy spec for perf sampling on Android builds. Risks/study notes: many tests skip without kernel LSM hooks; user-build expectations intentionally require skipped/unwound samples rather than total absence of perf packets.

## `sources/perfetto/test/end_to_end_benchmark.cc`
Purpose: Google Benchmark harness for end-to-end producer and consumer throughput/CPU cost. Important symbols: `BenchmarkProducer`, `BenchmarkConsumer`, argument generators for saturated/constant-rate scenarios, and counters like `Ser CPU`, `Ser ns/m`, `Con Speed`. Dependencies: benchmark library, `TestHelper`, fake producer, timing APIs, and deterministic test-event payloads. Integration role: performance regression measurement rather than correctness-only testing. Risks/study notes: functional-only mode is controlled by `BENCHMARK_FUNCTIONAL_TEST_ONLY`; producer/consumer rates are synthesized from test-config knobs.

## `sources/perfetto/test/end_to_end_shared_memory_fuzzer.cc`
Purpose: libFuzzer target that feeds arbitrary bytes through a fake producer into Perfetto shared-memory ingestion. Important symbols: inner `FakeProducer`, `FuzzerFakeProducerThread`, `FuzzTestHelper` overriding `ReadTraceData` to skip validation, and `LLVMFuzzerTestOneInput`. Dependencies: IPC producer client, trace writer, service startup, and raw proto append APIs. Integration role: robustness testing for shared-memory transport and parser paths under malformed payloads. Risk/study note: it intentionally avoids semantic verification because corruption is expected.

## `sources/perfetto/test/fake_producer.cc`
Purpose: reusable test producer implementation for many integration tests and benchmarks. Important symbols: `FakeProducer::Connect`, `OnConnect`, `StartDataSource`, `ProduceStartupEventBatch`, `ProduceEventBatch`, `Flush`, `SetupFromConfig`, `EmitEventBatchOnTaskRunner`, and startup reservation ID `kStartupTargetBufferReservationId`. Dependencies: IPC producer client, shared-memory arbiter, trace writer, `TestConfig` proto, and low-level client internals for `unix_socket_fd()`. Integration role: central deterministic event source used across tests, including startup tracing and trigger activation. Risks/study notes: `OnDisconnect` is fatal, rate limiting is wall-clock based, and payload generation assumes `message_size_ > 1`.

## `sources/perfetto/test/fake_producer.h`
Purpose: public interface for the reusable test fake producer. Important API: connection with optional producer-supplied SHM/arbiter, startup and normal batch production, manual `RegisterDataSource/CommitData/Sync/ActivateTrigger`, and test-only `unix_socket_fd()`. Dependencies: producer IPC interfaces, `TraceWriter`, generated `TestConfig`, and thread checker. Integration role: abstraction layer consumed by tests instead of reimplementing producers. Study note: startup tracing support is a first-class feature here, not an afterthought.

## `sources/perfetto/test/ftrace_integrationtest.cc`
Purpose: integration tests for the `linux.ftrace` producer and related kernel-symbol/stat behavior. Important symbols: `PerfettoFtraceIntegrationTest` setup that mounts/controls `Tracefs`, tests for basic producer output, flush behavior via trace marker, kernel address symbolization, and reporting of unknown ftrace/atrace failures in `FtraceStats`. Dependencies: `Tracefs`, `FtraceController`/probes, `TestHelper`, ftrace-related protos, and optional Android app utilities. Integration role: exercises actual kernel tracing paths rather than fake producer paths. Risks/study notes: highly environment-dependent; Linux may require tracefs permissions or root, and several tests are build/arch-gated due to flakiness or kernel constraints.

## `sources/perfetto/test/gtest_and_gmock.h`
Purpose: warning-suppressed umbrella include for GTest/GMock. Important configuration: compiler diagnostic push/pop, suppression of several warnings, and re-export of core gtest/gmock headers via IWYU pragmas. Dependencies: compiler support and `PERFETTO_OS_NACL` buildflag for one conditional suppression. Integration role: standardizes test includes and keeps third-party warnings from polluting builds. Study note: this is build hygiene, not runtime behavior.

## `sources/perfetto/test/gtest_logcat_printer.cc`
Purpose: Android-only test listener that mirrors GTest lifecycle events into logcat. Important symbols: `LogcatPrinter`, overridden `OnTestCaseStart/End` and `OnTestStart/End`, and constructor-based `SetupGtestLogcatPrinter()`. Dependencies: `__android_log_print` and GTest listener APIs. Integration role: correlates native test progress with logcat timestamps for debugging device-side failures. Risk/study note: uses deprecated `TestCase` API names, which is acceptable here only because the build already suppresses gtest warnings.

## `sources/perfetto/test/integrationtest_initializer.h`
Purpose: declaration of a small registration mechanism for code that must run before integration-test `main()` executes tests. Important API: `RegisterHeapprofdEndToEndTestInitializer` and `RegisterApiIntegrationTestInitializer`. Dependencies: none beyond the eventual implementation in `integrationtest_main.cc`. Integration role: controlled pre-test initialization without relying on fragile static init ordering alone. Study note: comments are explicit that the verbosity is intentional to avoid static-initialization pitfalls.

## `sources/perfetto/test/integrationtest_main.cc`
Purpose: custom `main()` for integration tests with pre-GTest initializer hooks. Important symbols: two static function pointers, corresponding register functions with `PERFETTO_CHECK` single-registration enforcement, and `main()` invoking registered initializers before `InitGoogleTest`/`RUN_ALL_TESTS()`. Dependencies: logging check macro and gtest. Integration role: executable entry point for suites needing setup beyond plain gtest main. Risk/study note: only one initializer of each category can be registered.


