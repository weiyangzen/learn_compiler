## `sources/perfetto/test/priority_boost_integrationtest.cc`
- Purpose: integration test for trace-session priority boosting on `traced` and `traced_probes`, with dual execution modes: real Android/Linux daemon processes or in-process Linux threads under `PERFETTO_START_DAEMONS`.
- Important symbols: `PerfettoPriorityBoostIntegrationTest`, `MockSchedOsHooks`, `CreateTraceConfigWithDataSourcePriorityBoost`, `TestHelperStartTraceAndWaitForTraced`, `GetRealSchedInfo`. It overloads `==`/`<<` for `base::SchedOsHooks::SchedOsConfig` to make gtest assertions readable.
- Dependencies/integration: uses `TestHelper`, `ProbesProducerThread`, generated `PriorityBoostConfig`/`TraceConfig` protos, and `base::ScopedSchedBoost::ResetForTesting`. On Android it inspects `/proc/<tid>/stat`; in daemon-start mode it intercepts scheduler changes with a mock.
- Risks/study notes: relies on fixed `/proc/stat` field positions and exact scheduler/nice expectations (`FIFO 42`, `nice -7`, `nice -13`), so kernel or implementation changes could break it. `first_time` service startup caching in `TestHelperStartTraceAndWaitForTraced` also makes ordering/statefulness worth remembering.

## `sources/perfetto/test/producer_socket_fuzzer.cc`
- Purpose: libFuzzer entrypoint that sends arbitrary bytes to the producer socket to fuzz IPC/shared-memory setup paths.
- Important symbols: `FakeEventListener`, `FuzzSharedMemory`, `LLVMFuzzerTestOneInput`. `OnConnect` immediately `Send`s the fuzz buffer then trips a task-runner checkpoint.
- Dependencies/integration: depends on `base::UnixSocket`, `base::TestTaskRunner`, and `TestHelper::StartServiceIfRequired()` to stand up a tracing service before connecting.
- Risks/study notes: this is a very shallow harness: it only exercises connect/send behavior, assumes connect succeeds, and treats disconnect/data callbacks as fatal. Coverage is limited to server-side parsing reachable from initial socket input.

## `sources/perfetto/test/sanitizers/BUILD.gn`
- Purpose: GN target wiring for sanitizer smoke tests.
- Important configuration: `source_set("unittests")`, `testonly = true`, single source `sanitizers_unittest.cc`.
- Dependencies/integration: links `../../gn:default_deps` and `../../gn:gtest_and_gmock`; intended to be included in broader test builds rather than as a standalone executable.
- Risks/study notes: no sanitizer-specific build flags are set here, so effectiveness depends entirely on toolchain/build configuration upstream.

## `sources/perfetto/test/sanitizers/sanitizers_unittest.cc`
- Purpose: death tests verifying ASan/MSan/LSan/UBSan are actually active and catching representative faults.
- Important symbols/configuration: compile-time gates like `ADDRESS_SANITIZER`, `MEMORY_SANITIZER`, `LEAK_SANITIZER && NDEBUG`, `UNDEFINED_SANITIZER`; fallback `NoSanitizersConfigured` test prints a warning instead of failing.
- Dependencies/integration: pure gtest/gmock death tests plus libc/pthread; no Perfetto runtime coupling beyond namespace placement.
- Risks/study notes: regexes are sanitizer-output dependent, so toolchain wording changes can break tests. LSan is explicitly disabled in debug builds due to known behavior, which is a useful signal when interpreting missing coverage.

## `sources/perfetto/test/stress_test/BUILD.gn`
- Purpose: defines the stress-test runner and producer binaries.
- Important configuration: `executable("stress_test")` depends on generated embedded configs, `perfetto` CLI, `traced`, client APIs, regex/base support; `executable("stress_producer")` is the standalone producer workload process.
- Dependencies/integration: `data_deps` ensure `perfetto` and `traced` binaries are available at runtime; `configs` action generates the header consumed by `stress_test.cc`.
- Risks/study notes: runtime assumes sibling executables exist in the output dir; that coupling is deliberate and visible in `stress_test.cc`.

## `sources/perfetto/test/stress_test/configs/BUILD.gn`
- Purpose: build action that compiles textproto-like stress configs into a generated C++ header of embedded blobs.
- Important configuration: `action("configs")`, `sources` list controls manifest/order of embedded configs, `script = "../gen_configs_blob.py"`, output `stress_test_config_blobs.h`, exported include path via `public_configs`.
- Dependencies/integration: uses host `protoc` from `../../../gn:protoc($host_toolchain)` and feeds all listed `.cfg` files to the Python bundler.
- Risks/study notes: host-toolchain and Windows `.exe` handling are explicit. Because the header is generated from the `sources` list, config presence/order in the runner is build-file driven.

## `sources/perfetto/test/stress_test/configs/backfills.cfg`
- Purpose: high-backpressure stress scenario with one process and eight threads doing slow payload writes.
- Important configuration: `rate_mean: 100`, `payload_mean: 640`, `payload_write_time_ms: 100`, 10s trace, 500000 KB buffer.
- Dependencies/integration: feeds `StressTestConfig` and trace config for `perfetto.stress_test`.
- Risks/study notes: file is self-documented as currently failing with off-by-one `counter mismatch` errors across multiple sequences, so it appears to be a known regression reproducer more than a stable passing preset.

## `sources/perfetto/test/stress_test/configs/bursts.cfg`
- Purpose: bursty multi-process workload to test transient producer spikes.
- Important configuration: `num_processes: 10`, one thread each, steady 10 events/s then 250ms bursts every 2s at 1000 events/s with 512-byte payloads; 20 MB trace buffer.
- Dependencies/integration: used by the generated config blob set and interpreted by `stress_producer`.
- Risks/study notes: comments estimate aggregate bandwidth (~50 MB/s), so this preset is intended to exercise buffering/throughput rather than deep nesting or huge packets.

## `sources/perfetto/test/stress_test/configs/heavy.cfg`
- Purpose: large-scale concurrency case with deep nesting and explicit producer shared-memory tuning.
- Important configuration: `32` processes, `10` threads each, `nesting: 10`, burst mode enabled, trace buffer `320000 KB`, producer shm `4000 KB`, page size `4 KB`.
- Dependencies/integration: uniquely exercises `trace_config.producers` settings alongside stress producer behavior.
- Risks/study notes: very large thread/process counts make this the strongest scheduler/resource stressor in the visible preset set.

## `sources/perfetto/test/stress_test/configs/simple.cfg`
- Purpose: small deterministic baseline workload.
- Important configuration: single process/thread, `max_events: 1000`, `nesting: 8`, steady `500` events/s with `128`-byte payloads, 3s trace.
- Dependencies/integration: likely the easiest starter case for understanding producer/validator behavior.
- Risks/study notes: because `max_events` caps output, actual packet counts can stop before trace duration ends.

## `sources/perfetto/test/stress_test/configs/stalls.cfg`
- Purpose: high-volume large-payload case aimed at stall behavior.
- Important configuration: `8` processes, `4` threads each, `max_events: 10000`, `1000` events/s, `10000`-byte payloads, huge `500000 KB` buffer.
- Dependencies/integration: pairs well with the producer’s `kStall` buffer exhausted policy.
- Risks/study notes: comments estimate 10 MB/s per thread; this preset is likely meant to drive blocking/backpressure rather than discard behavior.

## `sources/perfetto/test/stress_test/configs/xxl_packets.cfg`
- Purpose: giant-packet scenario with discard-on-full buffers.
- Important configuration: `4` threads, `max_events: 5`, `nesting: 2`, `payload_mean: 8000000`, `payload_write_time_ms: 100`, buffer `fill_policy: DISCARD`.
- Dependencies/integration: explicitly tests behavior for very large nested packets under discard semantics.
- Risks/study notes: comments and config differ slightly (`32MB` comment vs nested 8MB halves yielding effectively 16MB per level), so comments should not be treated as authoritative.

## `sources/perfetto/test/stress_test/gen_configs_blob.py`
- Purpose: build helper that proto-encodes `.cfg` files and emits a hermetic C++ header embedding each config as a byte array.
- Important symbols: `find_protoc`, `main`, generated `StressTestConfigBlob` struct and `kStressTestConfigs[]`. It runs `protoc --encode=perfetto.protos.StressTestConfig`.
- Dependencies/integration: invoked from GN action; depends on the stress-test config proto schema under `protos/perfetto/config/stress_test_config.proto`.
- Risks/study notes: uses plain `dict` insertion order for emitted configs, which is fine in modern Python but historically implicit. It does little error handling beyond assertions and `check_output`, so build failures surface hard.

## `sources/perfetto/test/stress_test/stress_producer.cc`
- Purpose: standalone producer process that registers `perfetto.stress_test` and emits synthetic `TestEvent` packets according to a `StressTestConfig` read from stdin.
- Important symbols: global `g_cfg`, `StressTestDataSource`, nested `Worker`, `WorkerMain`, `FillPayload`, `kBufferExhaustedPolicy = kStall`. Packet contents include timestamp, `seq_value`, `counter`, `is_last`, and nested payload data.
- Dependencies/integration: uses Perfetto tracing client API, generated `StressTestConfig`, and `test_event.pbzero`. The runner launches many copies of this binary and later validates deterministic sequence/payload rules.
- Risks/study notes: `quit_` is not explicitly initialized in the constructor and is first set in `Start()`, so lifecycle assumptions matter. There is also an apparent typo/bug in `main`: `cfg.shmem_size_kb()` is assigned to `args.shmem_page_size_hint_kb` instead of a size field.

## `sources/perfetto/test/stress_test/stress_test.cc`
- Purpose: orchestrates end-to-end stress runs by starting `traced`, multiple `stress_producer` subprocesses, and the `perfetto` CLI, then parses the trace back to validate packet sequencing and payload integrity.
- Important symbols: `TestHarness`, `TestResult`, `ParsedTraceStats`, `ReadbackTrace`, `ParseTracePacket`, `CtrlCHandler`, `StressTestMain`. Validation checks per-sequence last-packet markers, LCG-generated `seq_value`, monotonic counters, nested payload symmetry/content, and thread counts.
- Dependencies/integration: consumes generated `kStressTestConfigs`, uses `base::Subprocess`, `protozero` low-level parsing, generated `TracePacket`/`TestEvent` decoders, and resource-usage accounting.
- Risks/study notes: results directory is deleted via shell `rm`/`rmdir`, subprocess health checks are time-based, and only the last producer’s `posix_rusage` is preserved. Parsing assumes trace packets are field `1` length-delimited in raw trace format, which is correct but intentionally low-level.

## `sources/perfetto/test/synth_common.py`
- Purpose: shared synthetic-trace construction library for many trace-processor tests.
- Important symbols: time helpers `ms_to_ns`/`s_to_ns`, compatibility helper `get_message_class`, large `Trace` builder with methods for ftrace, process tree, atrace, track events, frame timeline, GPU, power, binder, etc., plus `create_trace()` which loads descriptors dynamically.
- Dependencies/integration: depends on Python protobuf reflection (`descriptor_pool`, `message_factory`) and external descriptor-set files passed on the command line; nearly all synthetic `.py` traces in this subset build on it.
- Risks/study notes: API is broad and stateful via `self.packet`; call ordering matters because many helpers append to the current packet. Some methods use mutable default arguments (`[]`, `{}`), which is a Python smell even if harmless here because they are only iterated.

## `sources/perfetto/test/test_helper.cc`
- Purpose: implementation of a reusable integration-test harness for starting the service, connecting fake producers/consumers, issuing tracing commands, and synchronizing via task-runner checkpoints.
- Important symbols: `ProducerSocketForMode`, `ConsumerSocketForMode`, `TestHelper::ConnectConsumer`, `StartTracing`, `WaitForDataSourceConnected`, `QueryServiceStateAndWait`, `ReadTraceData`. It filters `full_trace_` into `trace_` by skipping metadata/system packets.
- Dependencies/integration: built on `ConsumerIPCClient`, `ServiceThread`, `FakeProducerThread`, `TestTaskRunner`, generated `TracePacket` and `TracingServiceState`.
- Risks/study notes: callbacks are moved and often nulled after one use, so reuse patterns matter. `WaitFor` uses polling every 0.5s rather than event-driven synchronization for some service-state checks.

## `sources/perfetto/test/test_helper.h`
- Purpose: declares the integration-test support layer used across Perfetto tests, including environment cleanup, in-process service hosting, fake producers, probes producer wrapper, and subprocess-fork helper `Exec`.
- Important symbols/configuration: `kDefaultTestTimeoutMs = 30000`, `TestEnvCleaner`, `ServiceThread`, `ProbesProducerThread`, `FakeProducerThread`, `TestHelper`, and non-Windows `Exec`. `TestHelper::Mode` selects `kStartDaemons` vs `kUseSystemService`.
- Dependencies/integration: ties together tracing IPC, shared-memory implementations, fake producer, default socket selection, and OS-specific service/probe startup.
- Risks/study notes: environment variable handling is central to isolation; many helpers assume move-only or single-use semantics. `Exec` exists specifically to avoid `fork()+threads` deadlock hazards, which is a key design constraint for these tests.

## `sources/perfetto/test/trace_processor/PRESUBMIT.py`
- Purpose: presubmit check enforcing SQL test naming under `trace_processor`.
- Important symbols: `RunAndReportIfLong`, `CheckChange`, `CheckSqlTest`. It flags any changed `*.sql` file not ending in `_test.sql`.
- Dependencies/integration: standard depot_tools-style `input_api`/`output_api` hook, `USE_PYTHON3 = True`.
- Risks/study notes: file naming is the only enforced policy visible here; it skips already-suffixed `_test.sql` and prints timing only for slow checks.

## `sources/perfetto/test/trace_processor/diff_tests/common/synth_1.py`
- Purpose: minimal synthetic trace generator with processes, a thread, sched switches, and CPU frequency changes.
- Important symbols/configuration: creates process tree entries for PIDs `1`, `2`, `4`, thread `3`; emits ftrace packets on CPUs `0` and `1`.
- Dependencies/integration: directly uses `synth_common.create_trace()` and writes serialized trace bytes to stdout for diff tests.
- Risks/study notes: useful as a compact example of `synth_common` usage and packet ordering; no extra metadata or validation logic is embedded.

## `sources/perfetto/test/trace_processor/diff_tests/include_index.py`
- Purpose: central registry that imports and enumerates all diff-test suites, then materializes them into `DiffTestBlueprint` instances.
- Important symbols: `fetch_all_diff_tests`, large categorized lists (`parser_tests`, `metrics_tests`, `stdlib_tests`, `syntax_tests`, `tables_tests`, `summary_tests`), plus special Chrome stdlib handling via `CHROME_STDLIB_TESTSUITES`.
- Dependencies/integration: depends on `python.generators.diff_tests.testing` and a very large set of test-suite modules under `diff_tests.*`; manipulates `sys.path` to allow package-style imports without name conflicts.
- Risks/study notes: this file is the manifest/index for trace-processor diff tests; import cost and accidental breakage surface here quickly. Ordering is explicit and affects aggregate test enumeration.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/ad_services_metric.py`
- Purpose: synthetic trace for the `ad_services_metric` metric, modeling latency slices for consent manager, ad ID/app set ID, and ODP operations.
- Important symbols/configuration: named constants like `CONSENT_MANAGER_INITIALIZATION_EVENT`, `AD_ID_CACHE_EVENT`, `ODP_MANAGER_EXECUTE_EVENT`; emits syscalls plus atrace begin/end slices on tids `42`/`43`.
- Dependencies/integration: uses `synth_common` atrace helpers and is consumed by `AndroidMetrics.test_ad_services_metric`.
- Risks/study notes: event names are the contract; metric behavior depends on these exact strings and durations encoded in nanoseconds.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_anr_metric.py`
- Purpose: synthetic trace covering multiple ANR-report patterns and subject strings for the Android ANR metric.
- Important configuration: system_server PID `1234`; emits paired `ErrorId:` and `Subject(for ErrorId ...)` atrace counters for many ANR categories, including broadcasts, input timeout, foreground service, job service, GPU hang, watchdog, etc.
- Dependencies/integration: built with `synth_common.add_atrace_counter`; consumed by `test_anr_metric`.
- Risks/study notes: heavily string-driven. It intentionally includes missing PID/subject variants to test parser robustness and classification fallbacks.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_different_ui_thread.py`
- Purpose: synthetic trace for CUJ blocking-call attribution when the UI thread is not the main thread and may be inferred either from explicit markers or hardcoded legacy behavior.
- Important symbols: `setup_trace`, `setup_cujs`, helpers for expected/actual frame events and `add_choreographer_and_draw_frame`. Defines two CUJs with separate UI-thread tids and frame timeline/atrace markers.
- Dependencies/integration: relies heavily on `synth_common` track events, frame timeline events, and atrace helpers; consumed by the blocking-calls CUJ metric test.
- Risks/study notes: test correctness hinges on exact `#UIThread`, `FT#beginVsync`, `FT#layerId`, and `FT#endVsync` marker naming. It deliberately places a blocking slice on the wrong thread to ensure exclusion.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_metric.py`
- Purpose: broad synthetic corpus for Android CUJ blocking-call metrics, including overlapping CUJs, render-thread work, top-level handlers, named binder transactions, and nested handlers.
- Important symbols: large `blocking_call_names`/`top_level_names`, helpers like `add_cuj_with_blocking_calls`, `add_cuj_with_top_level_slices`, `add_overlapping_cujs_with_blocking_calls`, `add_cuj_with_named_binder_transaction`.
- Dependencies/integration: uses `synth_common` extensively and is the main input for multiple tests: aggregated CUJ metric, unaggregated output, overlapping behavior, and binder naming.
- Risks/study notes: event names are intentionally curated to test inclusion/exclusion rules. This file is best read as a fixture spec for the metric’s matching logic.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_per_frame_metric.py`
- Purpose: synthetic trace for per-frame CUJ blocking-call attribution across multiple CUJ instances and frame-boundary-crossing slices.
- Important symbols: helpers `add_blocking_calls_per_frame_multiple_cuj_instance`, `add_blocking_call_crossing_frame_boundary`, `add_ignored_latency_cujs`; defines expected/actual frame events, Choreographer slices, render-thread `DrawFrames`, and blocking slices.
- Dependencies/integration: consumed by `test_android_blocking_calls_cuj_per_frame`; uses frame timeline plus atrace conventions from `synth_common`.
- Risks/study notes: built to test slicing/clipping against frame intervals, not just CUJ lifetime. Marker timestamps are precise and should be treated as intentional edge cases.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notif_shade_list_builder_metric.py`
- Purpose: synthetic trace for measuring time spent in `ShadeListBuilder.buildList` descendants related to notification inflation and shade-node modification.
- Important symbols: `add_slices`, `add_slice_with_children`, child name lists for inflation and modification phases.
- Dependencies/integration: used by `test_sysui_notif_shade_list_builder`; simple main-thread atrace-only trace.
- Risks/study notes: the metric likely keys off exact parent/child slice names, so the fixture is primarily a name-and-hierarchy contract.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notifications_blocking_calls_metric.py`
- Purpose: synthetic trace covering a set of SystemUI notification-related blocking-call slice names within one async CUJ.
- Important configuration: `blocking_call_names` list includes several `onMeasure` variants and a negative-control `"Should not be in the metric"`.
- Dependencies/integration: consumed by `test_android_sysui_notifications_blocking_calls`.
- Risks/study notes: minimal fixture with no frame markers; intended to validate pure slice-name based aggregation.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/sysui_update_notif_on_ui_mode_changed_metric.py`
- Purpose: same structural pattern as the shade-list-builder fixture, but targeting `updateNotifOnUiModeChanged` as the parent slice.
- Important symbols: `add_slices`, `add_slice_with_children`, inflation/modification child lists.
- Dependencies/integration: consumed by `test_sysui_update_notif_on_ui_mode_changed`.
- Risks/study notes: another hierarchy/name-contract fixture; useful for comparing sibling metric implementations.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/tests.py`
- Purpose: Android trace-processor diff-test suite registering many metric validations.
- Important symbols: `AndroidMetrics(TestSuite)` with `DiffTestBlueprint` methods that bind traces, SQL metrics, and expected outputs. It mixes synthetic `Path(...)`, repository data traces via `DataPath(...)`, inline `TextProto`, and `MetricV2SpecTextproto`.
- Dependencies/integration: acts as the suite-level manifest consumed by `include_index.py`; covers metrics like ANR, binder, blocking calls, boot, broadcasts, Wattson, multiuser, ad services, etc.
- Risks/study notes: this file is the authoritative mapping from fixture to metric under test. It is broad, and many expectations are inline textproto/csv, so edits here directly redefine golden behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/camera/tests.py`
- Purpose: small camera metric diff-test suite.
- Important symbols: `Camera(TestSuite)` with two tests for aggregated `android_camera` and unaggregated `android_camera_unagg`.
- Dependencies/integration: both tests use the same `camera-ion-mem-trace` data trace; suite is imported by `include_index.py`.
- Risks/study notes: inline expected textproto for the aggregated case shows the numeric contract the metric must preserve.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_long_tasks_delaying_input_processing_compare_default_test.sql`
- Purpose: SQL diff test ensuring the default Chrome input-processing-delay metric behaves consistently when both LongTask and top-level tracing are present.
- Important configuration: runs `chrome/chrome_tasks_delaying_input_processing.sql` with argument `duration_causing_jank_ms = 4`, then selects `full_name`, `duration_ms`, `slice_id`.
- Dependencies/integration: intended to be compared against a separate LongTask-specific test mentioned in comments.
- Risks/study notes: comments explain the test oracle: identical task selection under dual-source input conditions.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_reliable_range_test.sql`
- Purpose: thin wrapper test for the `chrome_reliable_range.sql` metric.
- Important configuration: runs the metric and selects `start`, `reason`, `debug_limiting_upid`, `debug_limiting_utid`.
- Dependencies/integration: reused by multiple blueprint methods in `metrics/chrome/tests.py` with different input traces.
- Risks/study notes: output schema itself documents what the metric is expected to explain when the reliable range is limited.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_scroll_helper.py`
- Purpose: reusable helper class for generating Chrome scroll latency slices in synthetic traces.
- Important symbols: `ChromeScrollHelper.begin/update/end`, internal IDs `id` and `gesture_id`; `update` supports `gets_to_gpu=False` to model discarded events.
- Dependencies/integration: uses `synth_common.add_input_latency_event_slice` and `ms_to_ns`; consumed by `scroll_jank_gpu_check.py`.
- Risks/study notes: state increments after each event, so helper reuse assumes ordered event emission. It encodes the key test condition for GPU-visible vs discarded updates.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/frame_times_metric_test.sql`
- Purpose: basic SQL diff test for `experimental/frame_times.sql`.
- Important configuration: runs the metric then selects all rows from `AvgSurfaceFps`.
- Dependencies/integration: directly exercises an experimental metric output table rather than a proto metric.
- Risks/study notes: minimal test surface; failures here likely reflect table-shape or FPS-calculation changes.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes.py`
- Purpose: synthetic trace for modified Chrome RAIL-mode calculation with VSyncs and renderer/gpu activity.
- Important configuration: process tracks `1234`, `4567`, `7890`; GPU `VSync` slices at 60Hz-like cadence with skips/gaps; rail mode slices include response/load/idle/animation combinations.
- Dependencies/integration: uses `synth_common.add_rail_mode_slice`, `add_track_event_slice`, and Chrome metadata; intended for Chrome metric tests around adjusted foreground-idle transitions.
- Risks/study notes: comments describe the semantic edge case: skipped frames should not immediately return to foreground idle, but larger gaps should.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_extra_long.py`
- Purpose: variant of the modified RAIL-mode fixture where the trace is made extremely long.
- Important configuration: idle mode becomes open-ended (`dur=-1`) after 1s; an extra `VSync` at `s_to_ns(1000)` extends total trace duration beyond 10 minutes.
- Dependencies/integration: same `synth_common` rail-mode machinery as sibling fixtures.
- Risks/study notes: comment says the extra-long trace should cause the trace to be completely excluded, so this specifically tests cutoff/validity heuristics.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_long.py`
- Purpose: long-gap RAIL-mode fixture ensuring mode extension is bounded by process activity rather than total trace end.
- Important configuration: same open-ended idle mode as above, but the extra event is only at 25s.
- Dependencies/integration: sibling of other modified-rail fixtures.
- Risks/study notes: isolates “long but not too long” behavior distinct from the 1000s exclusion case.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_no_vsyncs.py`
- Purpose: control fixture for modified RAIL-mode behavior without any VSync guidance.
- Important configuration: only rail-mode slices for two tracks; no GPU track or input markers.
- Dependencies/integration: useful for testing fallback logic when frame cadence data is absent.
- Risks/study notes: expected behavior here should come solely from rail slices, making it a good baseline against VSync-driven variants.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_with_input.py`
- Purpose: RAIL-mode fixture combining VSyncs with input latency events.
- Important configuration: same VSync cadence as `modified_rail_modes.py`, plus `InputLatency::GestureScrollBegin` and `GestureScrollEnd` slices spanning part of the animation region.
- Dependencies/integration: extends the RAIL-mode scenario with user-input context via `synth_common`.
- Risks/study notes: meant to test interactions between animation cadence and input-derived foreground behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/proto_content_test.sql`
- Purpose: SQL test for experimental proto-content introspection tables.
- Important configuration: joins `experimental_proto_content` with `experimental_proto_path`, groups by `path`, sorts by summed `total_size`, and returns top 10.
- Dependencies/integration: consumed by a Chrome diff test against a real trace.
- Risks/study notes: schema names are experimental; changes to introspection table semantics would affect this directly.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_flow_event_queuing_delay_general_validation_test.sql`
- Purpose: validation query for `chrome/scroll_flow_event_queuing_delay.sql`, checking aggregate sanity rather than exact per-row output.
- Important configuration: counts total scroll updates, total flow-event steps, janky steps, and unique steps from `scroll_flow_event_queuing_delay`.
- Dependencies/integration: comments encode expected cardinalities for the example trace and explain the reasoning.
- Risks/study notes: this is a robust high-level invariant test; failures indicate broad logic regressions rather than formatting changes.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_general_validation_test.sql`
- Purpose: sanity/invariant validation for `chrome/scroll_jank.sql`.
- Important configuration: computes counts, total scroll duration, non-coalesced update counts/durations, janky proportions, and `avg_vsync_interval`.
- Dependencies/integration: comments describe the specific gesture IDs and manual expectations used as the oracle.
- Risks/study notes: this test documents the metric’s semantics well, especially that only valid begin/end pairs and non-coalesced updates count.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_gpu_check.py`
- Purpose: synthetic trace proving that scroll updates discarded before reaching GPU should not contribute to jank calculations.
- Important symbols: uses `ChromeScrollHelper` to emit two gestures, one with a janky GPU-visible update and one with a janky-duration update flagged `gets_to_gpu=False`.
- Dependencies/integration: consumed by Chrome scroll-jank tests; depends on `chrome_scroll_helper.py` and `synth_common`.
- Risks/study notes: this is a targeted behavioral fixture for a subtle exclusion rule.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests.py`
- Purpose: major Chrome metric diff-test suite covering histogram/user-event/study hashes, reliable range, slice names, stack samples, proto content, and more.
- Important symbols: `ChromeMetrics(TestSuite)` methods returning `DiffTestBlueprint`s with inline textproto/csv expectations or referenced SQL files. Several tests reuse helper SQL like `chrome_reliable_range_test.sql` and `proto_content_test.sql`.
- Dependencies/integration: imported by `include_index.py`; binds real data traces, synthetic textproto traces, and metric SQL names.
- Risks/study notes: this file defines the visible contract for many Chrome metrics. Inline golden outputs are concise but semantically dense, especially around reliable-range reasons and proto-content tables.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_args.py`
- Purpose: Chrome diff-test suite focused on argument-processing behaviors and some async JSON trace parsing sanity checks.
- Important symbols: `ChromeArgs(TestSuite)` tests `chrome_unsymbolized_args`, async-trace slice counts, and `chrome_args_class_names`.
- Dependencies/integration: uses synthetic textproto inputs, JSON traces via `DataPath`, and inline expected textproto/csv. Imported by `include_index.py`.
- Risks/study notes: the unsymbolized-args test encodes expected lookup-ID derivation behavior; the slice-count tests are simple parser regressions guards for async trace imports.
