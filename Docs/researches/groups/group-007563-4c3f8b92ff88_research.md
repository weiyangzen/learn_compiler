## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_processes.py`
Purpose: diff-test suite for Chrome process/thread extraction and missing-process heuristics. Important symbols: `ChromeProcesses(TestSuite)` with tests around `RUN_METRIC('chrome/chrome_processes.sql')`, `chrome_process`, `chrome_thread`, and `experimental_missing_chrome_processes`; it also checks args keys like `chrome.process_type` and active-processes arg expansion. Dependencies/integration: uses `DiffTestBlueprint`, `DataPath`, `TextProto`, `Csv`, `Path` from the diff-test harness and validates metric output against both real traces and tiny synthetic protos. Risks/study notes: coverage is schema-sensitive and order-sensitive; notable edge cases are swapper `tid_override: 0`, empty `chrome_process {}` descriptors, and both legacy and extension forms of active-process fields.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_scroll_jank.py`
Purpose: validates the `chrome_scroll_jank_v3` metric on a real trace. Important symbols: `ChromeScrollJankMetrics.test_chrome_scroll_jank_v3`, `Metric('chrome_scroll_jank_v3')`, expected proto fields like `trace_num_frames`, `trace_num_janky_frames`, per-scroll `scroll_jank_causes`, and `vsync_interval_ms`. Dependencies/integration: pure harness wrapper over a `DataPath` trace, asserting serialized metric proto shape/content. Risks/study notes: brittle to algorithm retuning and floating-point changes; useful as a golden for cause naming and per-scroll aggregation behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/codecs/tests.py`
Purpose: smoke-test for codec metrics on a frame-decoder trace. Important symbols: `Codecs.test_codecs_framedecoder_metric`, `Metric('codec_metrics')`, trace `codec-framedecoder-trace.pftrace`, and golden output path `codec-framedecoder-trace.out`. Dependencies/integration: minimal diff-test harness usage, delegating all logic to the metric implementation. Risks/study notes: this file gives almost no semantic detail beyond metric wiring; study the `.out` file for asserted fields.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/common/tests.py`
Purpose: tests the `clone_duration` metric for service clone timing per buffer. Important symbols: `CloneDurationMetrics`, `Metric('clone_duration')`, proto fields `clone_started`, `buffer_cloned`, and expected output `clone_duration.by_buffer { buffer, duration_ns }`. Dependencies/integration: synthetic `TextProto` traces emulate service events; metric is expected to emit nothing when start or clone events are missing. Risks/study notes: semantics hinge on timestamp deltas and presence/absence rules; good reference for “empty metric instead of partial result” behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/frame_timeline_metric.py`
Purpose: synthetic trace generator for Android frame timeline metric tests. Important symbols: enum-like classes `JankType`, `PresentType`, `PredictionType`; repeated `trace.add_actual_surface_frame_start_event(...)` / `trace.add_frame_end_event(...)` calls build specific jank combinations and `jank_score` values across several PIDs. Dependencies/integration: depends on `synth_common.create_trace()` and writes serialized proto bytes to `stdout`; consumed later as a trace script by diff tests. Risks/study notes: bitmask combinations such as `JANK_APP_DEADLINE_MISSED | JANK_BUFFER_STUFFING` are the key ABI-like detail; duplicate tokens/display-frame tokens intentionally probe aggregation/dedup behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/tests.py`
Purpose: binds the synthetic frame-timeline generator to the metric under test. Important symbols: `FrameTimeline.test_frame_timeline_metric`, `trace=Path('frame_timeline_metric.py')`, `Metric('android_frame_timeline_metric')`, expected golden `frame_timeline_metric.out`. Dependencies/integration: runs the Python trace generator as input, then compares metric output to a golden file. Risks/study notes: the comment narrows intended coverage to App Deadline Missed collection, so missing other jank classes here is deliberate.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_doframe_depth.py`
Purpose: synthetic graphics trace focused on nested `Choreographer#doFrame` depth and related draw/GPU slices. Important symbols: constants `PID`, `RTID`, helper builders like `add_main_thread_atrace_from_depth` and `add_frame_from_depth`, plus optional `resync` and GPU fence variants. Dependencies/integration: uses `synth_common`, process/thread/package descriptors, and atrace events to manufacture frames with depth 0..3. Risks/study notes: `add_gpu_thread_atrace` begins but does not end a slice in this snippet, so consumers must tolerate incomplete or intentionally simplified GPU modeling; also note the `65_00_000` timestamp typo-like literal is still valid Python (`6500000`) and may be intentional shorthand.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj.py`
Purpose: large synthetic trace for `android_jank_cuj` covering CUJ lifecycle, app/SF frames, sched, JIT, binder, GPU, and RenderEngine causes. Important symbols: many helpers (`add_frame`, `add_sf_frame`, `add_actual_surface_frame_events`, etc.), CUJ track ids/constants, and emitted counters such as `#totalFrames`, `#missedFrames`, `#weightedJank`, `#maxFrameTimeMillis`. Dependencies/integration: relies on `synth_common` to emit process/thread descriptors, track slices, frame-timeline events, sched slices, binder transactions, and SurfaceFlinger activity. Risks/study notes: this is the core fixture for several downstream tests; important edge cases include canceled CUJs, unmatched actual timeline slices, multi-layer frames, delayed starts, stuffing vs missed classification, and second-layer association with a later SF frame.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj_query_test.sql`
Purpose: SQL-side integration test for querying correlated jank causes after running `android/android_jank_cuj.sql`. Important symbols: materialized views over `android_jank_cuj_slice` / `android_jank_cuj_sf_slice`, helper functions `android_jank_correlate_frame_slice` and `android_jank_correlate_frame_slice_impl`, and final `UNION ALL` over per-query aggregate tables. Dependencies/integration: assumes metric-created tables/views exist and exercises both app-thread and SF-thread correlation paths. Risks/study notes: table/function names are hard contract points; this file is useful for understanding extension/query APIs exposed by the metric, not just its final proto.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composer_execution.py`
Purpose: synthetic trace for hwcomposer validation/present classification. Important symbols: nested atrace names `CompositionEngine::present`, `HwcPresentOrValidateDisplay`, `HwcPresentDisplay`, `HwcValidateDisplay`, plus worker-thread case via thread `15000`. Dependencies/integration: emitted slices are later grouped by `android/composer_execution.sql` into validation types such as unskipped, skipped, separated, and unknown. Risks/study notes: intentionally includes incomplete validation to ensure ignored/unknown handling; classification depends on slice nesting and thread identity.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composition_layer.py`
Purpose: synthetic counter trace for total HWC layer counts per display. Important symbols: repeated `trace.add_print(... 'C|10|HWComposer: Total Layer for PrimaryDisplay(0)|N')` plus a secondary-display sample. Dependencies/integration: consumed by `android/android_hwcomposer.sql`, which parses print-style counters into `total_layers`. Risks/study notes: repeated zeros and same-timestamp values probe dedup/transition behavior; only visible contract here is counter-string format.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/display_metrics.py`
Purpose: synthetic trace for display refresh-rate switching and `DisplayPowerController#updatePowerState` runtime. Important symbols: `panel_fps` print counters, duplicate 120/24 entries, and two `track_event_slice` calls named `DisplayPowerController#updatePowerState`. Dependencies/integration: used by `display_metrics` metric to compute refresh-rate switch counts/stats and update-power-state averages. Risks/study notes: comments document intended duplicate-handling semantics; timestamps are spaced in ns-like units but outputs are reported in ms/microseconds, so unit conversion matters.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/frame_missed.py`
Purpose: synthetic SurfaceFlinger missed-frame counter source. Important symbols: `PrevFrameMissed <display_id>|<0/1>` print events for displays `101` and `102`. Dependencies/integration: parsed by `android_surfaceflinger` metric for total/display-specific missed-frame counts and rates. Risks/study notes: sequence deliberately toggles states and repeats a missed state to verify transition accounting rather than raw sample count.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/gpu_metric.py`
Purpose: synthetic GPU memory-total trace across processes and global total. Important symbols: `add_gpu_mem_total_ftrace_event`, comments encoding expected max/min/avg calculations, and duplicate process name `app_2` for PID 2 and 3 to test name aggregation. Dependencies/integration: feeds `android_gpu` metric. Risks/study notes: averages are duration-weighted between samples, not arithmetic means; name-based aggregation is explicit in the comments and output expectations.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/surfaceflinger_gpu_invocation.py`
Purpose: synthetic trace for counting SurfaceFlinger GPU fence waits/invocations. Important symbols: main thread `Trace GPU completion fence N` slices, GPU completion thread `waiting for GPU completion N`, and one unmatched trace fence (`8`). Dependencies/integration: parsed by `android_surfaceflinger` metric into invocation counts and wait durations. Risks/study notes: overlapping and staggered fence waits test correlation logic; unmatched trace-fence events should not create bogus waits.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/tests.py`
Purpose: umbrella suite for graphics-related metrics. Important symbols: `GraphicsMetrics(TestSuite)` with tests for `android_surfaceflinger`, `android_gpu`, `android_jank_cuj`, `display_metrics`, `android_hwcomposer`, `g2d`, and custom SQL around `total_layers` and `hwc_execution_spans`. Dependencies/integration: mixes Python-generated traces, `DataPath` assets, inline SQL, and golden files/protos. Risks/study notes: good entry point for what graphics metrics expose publicly; several tests are query-shape tests over metric-generated tables rather than only final proto output.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/irq/tests.py`
Purpose: smoke-test for IRQ runtime metric. Important symbols: `IRQ.test_irq_runtime_metric`, `Metric('android_irq_runtime')`, trace asset `irq_runtime_metric.textproto`, golden `irq_runtime_metric.out`. Dependencies/integration: pure harness wrapper. Risks/study notes: source gives no algorithm detail; inspect golden/metric SQL for semantics.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_ion.py`
Purpose: synthetic ION allocation/free trace. Important symbols: `add_ion_event` with `heap_name`, `len`, and optional `size`; heaps `system` and `adsp`. Dependencies/integration: consumed by `android_ion` metric. Risks/study notes: mixture of `len` and `size` fields is intentional and likely tests parser handling of alloc deltas vs current allocation totals.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_by_priority.py`
Purpose: synthetic RSS/OOM-score trace for memory-by-priority breakdown. Important symbols: member ids `file_member`, `anon_member`, `swap_member`; `add_rss_stat`; `add_oom_score_update` flipping process 3/4 between low and high priority buckets. Dependencies/integration: feeds `android_mem`. Risks/study notes: early RSS samples occur before OOM score is known and comments say they should be ignored in breakdowns; timeline explicitly tests bucket migration over time.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_delta.py`
Purpose: synthetic monotonically changing RSS samples for delta/min/max/avg computation. Important symbols: one process `com.my.pkg`, repeated `file_member` rss samples from 10000 down to 6000. Dependencies/integration: consumed by `android_mem`. Risks/study notes: verifies counter-like interpretation of RSS values, not allocation events.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_systrace_lmk.py`
Purpose: synthetic low-memory-killer trace combining OOM score metadata and systrace LMK slice. Important symbols: `add_oom_score_update` for victim PID 3 and atrace slice `lmk,3,1,900`. Dependencies/integration: feeds `android_lmk`. Risks/study notes: string format in the atrace buffer is a parser contract; the output is expected to bucket by the score from the LMK event, not the earlier process OOM score.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/tests.py`
Purpose: broad memory metric suite covering ION, DMA heap, fastrpc, Android memory, LMK, CMA, and DMA-buffer tracks/counters. Important symbols: metrics `android_ion`, `android_dma_heap`, `android_fastrpc`, `android_mem`, `android_lmk`, `android_lmk_reason`; direct SQL over `slice`, `thread_counter_track`, `args`; many inline `TextProto` fixtures. Dependencies/integration: centralizes parser+metric coverage for memory tables and output protos. Risks/study notes: several tests assert raw storage artifacts (`mem.dma_buffer` track names, `inode` args), so schema drift in intermediate tables will break them even if high-level metrics remain correct.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/network/tests.py`
Purpose: smoke-test for network performance metric. Important symbols: `NetworkMetrics.test_netperf_metric`, `Metric('android_netperf')`, `netperf_metric.textproto`, `netperf_metric.out`. Dependencies/integration: minimal harness binding. Risks/study notes: no visible semantic detail beyond metric name and input/output assets.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/power/tests.py`
Purpose: query-oriented test for Android P-state helper after running `android/p_state.sql`. Important symbols: `P_STATE_OVER_INTERVAL(2579596465618, 2579606465618)` and trace `cpu_counters.pb`. Dependencies/integration: exercises metric-defined SQL functions/tables rather than a final proto metric. Risks/study notes: interval query API is part of the contract here; changes to helper function signature or interval semantics will surface here.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/simpleperf_event.py`
Purpose: synthetic simpleperf counter trace across tids and CPUs. Important symbols: atrace-counter names like `instructions_tid100_cpu0` and `cpu-cycles_tid101_cpu0`, plus process/thread layout for `process_a`, `process_b`, and `simpleperf`. Dependencies/integration: consumed by `android_simpleperf`. Risks/study notes: event names encode metric kind, tid, and cpu in the string, so parser correctness depends on that exact naming convention; timestamps are intentionally out of order.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/tests.py`
Purpose: profiling metric suite for unsymbolized frames, simpleperf, Java heap stats/histograms/class stats. Important symbols: metrics `unsymbolized_frames`, `android_simpleperf`, `java_heap_stats`, `java_heap_histogram`, `java_heap_class_stats`; also a no-heap-graph empty-result case. Dependencies/integration: mixes textproto fixtures, Python-generated trace, and golden files. Risks/study notes: exposes expected proto schemas for heap metrics and the lookup-id normalization used by `unsymbolized_frames`.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup.py`
Purpose: baseline synthetic Android startup trace with one successful warm start, fully drawn slice, and one failed launch. Important symbols: `MetricsLogger:launchObserverNotifyIntentStarted`, async `launching: ...`, `activityStart`, `activityResume`, `reportFullyDrawn()`, sched slices across PIDs 3 and 4. Dependencies/integration: feeds `android_startup`. Risks/study notes: comments document classification assumptions; successful startup must align intent, launching async slice, and finish notification, while mismatched failed-launch package name tests rejection.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution.py`
Purpose: synthetic startup trace focused on attribution of dex, verify-class, class-init, JIT, GC, and binder costs. Important symbols: long-lived startup window `LAUNCH_START_TS`..`LAUNCH_END_TS`, named threads (`Jit thread pool`, `HeapTaskDaemon`, `Binder`, `fonts`), `OpenDexFilesFromOat`, `VerifyClass`, `L...;` class-init slices, and binder transactions. Dependencies/integration: consumed by `android_startup` attribution logic. Risks/study notes: it distinguishes by both slice name and thread role; many near-miss cases are included intentionally (matching name on wrong thread, matching thread with wrong name, slices outside startup).

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution_slow.py`
Purpose: slow-timescale variant of startup attribution with dense repeated JIT slices. Important symbols: `to_s(ts)` scaling helper, loops generating many `JIT compiling` slices, otherwise similar event taxonomy to the fast version. Dependencies/integration: same metric path as the fast fixture, but exercises longer-duration and larger-volume behavior. Risks/study notes: useful for performance/regression testing in attribution SQL because it increases slice count substantially while preserving semantics.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_battery.py`
Purpose: synthetic battery-counter trace for battery metric output. Important symbols: `add_battery_counters` and `add_battery_counters_no_curr_ua`, with charge, capacity, current, avg current, and voltage values over four timestamps. Dependencies/integration: feeds `android_batt`. Risks/study notes: one sample intentionally omits instantaneous current, so metric code must tolerate partial battery samples when computing aggregates.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown.py`
Purpose: startup trace tailored to breakdown of start-proc, bindApplication, activity lifecycle, inflate/resources work, and dexopt-status slices. Important symbols: `to_s`, `Start proc: ...`, nested `performCreate`, `inflate`, `ResourcesManager#getResources`, `performResume`, and oat-status atrace names. Dependencies/integration: consumed by `android_startup` breakdown logic alongside `sched` and `cpufreq` samples. Risks/study notes: includes obviously inconsistent `performResume` end time (`187` before start `193`) in the visible text, so parsers/metrics must be robust to malformed slices.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown_slow.py`
Purpose: slow-timescale variant of startup breakdown. Important symbols: same shape as fast version but all timestamps are scaled via `to_s`, and one oat-status string uses different artifact metadata. Dependencies/integration: same `android_startup` metric path, exercising slow-start heuristics and unit handling. Risks/study notes: the shifted `ResourcesManager#getResources` start and different odex path/metadata make it useful for duration/window sensitivity.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast.py`
Purpose: synthetic startup with one broadcast dispatch/receive overlapping a launch. Important symbols: async `launchingActivity#1`, `Broadcast dispatched from android...`, `broadcastReceiveReg: x`, and completion instant `launchingActivity#1:completed:...`. Dependencies/integration: feeds `android_startup` broadcast counting. Risks/study notes: minimal fixture isolates single-broadcast attribution logic.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_broadcast_multiple.py`
Purpose: stress variant for startup broadcast counting with many small broadcast slices. Important symbols: loops over dispatch and receive slices across dense timestamp ranges. Dependencies/integration: same broadcast accounting path as the single-broadcast fixture. Risks/study notes: useful for testing aggregation/dedup rather than simple presence.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_cpu.py`
Purpose: synthetic CPU frequency + sched trace for `android_cpu` startup-adjacent metrics. Important symbols: `add_cpufreq` on CPUs 0 and 6, processes/threads 1..6, and sched slices moving different threads across both CPUs. Dependencies/integration: feeds `android_cpu`. Risks/study notes: track names and output are not shown here, but the fixture clearly tests per-process attribution under changing frequencies and multi-CPU execution.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat.py`
Purpose: synthetic startup launches to detect overlap with `dex2oat64` and `installd` activity. Important symbols: four `launchingActivity#N` windows, package list for four apps, and sched slices for PIDs 10 and 11. Dependencies/integration: feeds `android_startup`. Risks/study notes: cases cover neither helper active, only dex2oat, only installd, and both; correlation is by launch interval overlap, not direct causal linkage.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_installd_dex2oat_slow.py`
Purpose: slow-timescale version of installd/dex2oat overlap testing. Important symbols: `to_s` conversion and a prolonged third launch interval. Dependencies/integration: same metric path as fast version. Risks/study notes: likely verifies thresholds or wall-clock-based classification, not just discrete overlap.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention.py`
Purpose: synthetic launch trace for lock-contention attribution. Important symbols: main-thread `bindApplication`/`activityStart`/`activityResume`, contention slice names `Lock contention on ...`, separate binder thread, and launch completion instant. Dependencies/integration: feeds `android_startup`. Risks/study notes: explicitly distinguishes monitor vs non-monitor contention and filters by main-thread/process membership.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_lock_contention_slow.py`
Purpose: slow-timescale lock-contention variant. Important symbols: same event taxonomy as fast version with `to_s` scaling and a longer monitor-contention slice. Dependencies/integration: same startup metric path. Risks/study notes: primarily a duration/unit-stability test.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_minsdk33.py`
Purpose: startup fixture for newer package-list/debuggable-package-list handling and explicit hot-start completion string. Important symbols: `add_debuggable_package_list`, two `launchingActivity#N` sessions, completion suffix `completed-hot`, and one `activityResume` slice. Dependencies/integration: feeds `android_startup`. Risks/study notes: tests compatibility with min-SDK-33-style metadata and hot-start labeling.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_powrails.py`
Purpose: synthetic power-rail samples for `android_powrails`. Important symbols: `add_power_rails_desc` for three rails and `add_power_rails_data` at 5 ms and 7 ms. Dependencies/integration: consumed by power-rail metric logic. Risks/study notes: tiny fixture isolates rail-description lookup and delta/aggregation behavior.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_process_track.py`
Purpose: tests startup-to-process association across process death and restart. Important symbols: helper `add_startup(trace, ts, pid)`, `add_newtask`, `add_process_free`, first startup on PID 3 followed by free, second on PID 4. Dependencies/integration: feeds `android_startup`. Risks/study notes: validates that historical process reuse does not make one startup attach to multiple processes.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_slow.py`
Purpose: slow-timescale variant of the baseline startup trace, with added blocked-reason info. Important symbols: `to_s`, same successful/failed launch structure as `android_startup.py`, plus `add_sched_blocked_reason(... io_wait=1 ...)`. Dependencies/integration: feeds `android_startup`. Risks/study notes: tests long-duration state accounting, especially interruptible sleep vs blocking I/O within startup.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_unlock.py`
Purpose: synthetic trace to flag unlock work overlapping a startup. Important symbols: `KeyguardUpdateMonitor#onAuthenticationSucceeded` in `com.android.systemui` during a `launchingActivity#1` interval. Dependencies/integration: feeds `android_startup`. Risks/study notes: correlation is temporal and cross-process; minimal fixture isolates unlock detection.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests.py`
Purpose: small startup suite for installd/dex2oat overlap, unlock overlap, and a real warm-start trace. Important symbols: `Metric('android_startup')`, traces `android_startup_installd_dex2oat*.py`, `android_startup_unlock.py`, and `api31_startup_warm.perfetto-trace`. Dependencies/integration: mostly golden-file-backed harness entries. Risks/study notes: this file is a narrow smoke/regression entry, not full startup coverage.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_broadcasts.py`
Purpose: startup sub-suite dedicated to broadcast counting. Important symbols: `StartupBroadcasts` with tests for `android_startup_broadcast.py` and `android_startup_broadcast_multiple.py`. Dependencies/integration: simple harness bindings to `android_startup`. Risks/study notes: separation into its own file suggests broadcast behavior is a distinct regression surface.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_lock_contention.py`
Purpose: startup sub-suite for lock-contention attribution. Important symbols: `StartupLockContention` and two tests over fast/slow fixtures. Dependencies/integration: both call `Metric('android_startup')` with golden outputs. Risks/study notes: narrow regression surface around contention parsing and attribution thresholds.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_metrics.py`
Purpose: main startup-related metric suite, spanning startup, attribution, battery, CPU, and powrails. Important symbols: many `Metric('android_startup')` tests plus `android_batt`, `android_cpu`, `android_powrails`; inline expected proto for `android_batt`. Dependencies/integration: aggregates almost all startup synthetic fixtures and several adjacent metrics. Risks/study notes: strong goldens make this a useful map of public startup metric outputs, especially around `ttid`/`ttfd` and attribution variants.

## `sources/perfetto/test/trace_processor/diff_tests/metrics/webview/tests.py`
Purpose: validates `webview_jank_approximation` on a real trace asset. Important symbols: expected proto fields `webview_janks`, `webview_janks_without_startup`, `webview_app_janks`, `webview_total_janks`, `total_janks`. Dependencies/integration: straightforward diff-test harness using `webview_jank.pb`. Risks/study notes: only high-level counts are visible here; field naming suggests app-vs-webview partitioning and startup exclusion.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests.py`
Purpose: broad Android parser suite covering system-property import, binder transaction parsing, user-list dedup, and machine-id handling. Important symbols: `android_system_property`, tables `counter_track`, `slice`, module `android.user_list`, systrace binder events, and `machine_id`-scoped tracks. Dependencies/integration: uses `TextProto`, `Systrace`, SQL modules, and raw parser tables rather than higher-level metrics. Risks/study notes: valuable for parser contracts: counter/slice names (`ScreenState`, `DeviceStateChanged`), binder duration materialization, and dedup semantics for repeated user-list data.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_aflags.py`
Purpose: parser coverage for `android_aflags` packets and error logging. Important symbols: module table `android_aflags`, enum-like textual outputs (`read-write`, `local`, `aconfigd`, `boolean`), and `_trace_import_logs` row `android_aflags_errors`. Dependencies/integration: pure `TextProto` parser test. Risks/study notes: human-readable enum rendering is part of the asserted contract, not just raw numeric values.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_android_input_event.py`
Purpose: parser/module tests for Android input event tables, dispatch tables, and args expansion. Important symbols: module `android.input`, tables `android_key_events`, `android_motion_events`, `android_input_event_dispatch`, intrinsic raw-proto tables, and rich arg keys like `pointer[0].axis_value[...]`. Dependencies/integration: consumes `input_event_trace.textproto` and exercises normalized tables plus args fanout. Risks/study notes: schema is detailed and highly structured; this file is the clearest visible contract for how input protos become relational rows and arg names.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_bugreport.py`
Purpose: tests Android bugreport ZIP parsing into battery-stats history, logcat, dumpstate, intrinsic file ordering, and dumpsys-derived modules. Important symbols: tables `android_logs`, `android_dumpstate`, `__intrinsic_trace_file`, module `android.dumpsys.show_map`, and trace asset `bugreport-crosshatch-SPB5.zip`. Dependencies/integration: parser-level tests over a multi-file container trace. Risks/study notes: there are two methods named `test_android_bugreport_trace_types`; in Python the latter definition overrides the former within the class, so only the second survives unless the harness inspects functions before class creation.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_cpu_per_uid.py`
Purpose: parser tests for `cpu_per_uid_data` packets. Important symbols: `cluster_count`, repeated `uid` and `total_time_ms`, resulting counter track names `CPU for UID <uid> CL<cluster>`, and malformed-packet behavior. Dependencies/integration: pure `TextProto` parser test over counter materialization. Risks/study notes: malformed inputs are not rejected wholesale; the expected output shows partial accumulation from available values, which is an important resilience contract.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_dumpstate.py`
Purpose: parser tests for standalone dumpstate/raw-text and battery-stats checkin ingestion. Important symbols: `RawText`, table `android_dumpstate`, `ScreenState` counter of type `screen_state`, and `WakeLocks` track derived from checkin history lines. Dependencies/integration: exercises non-proto text parsing paths. Risks/study notes: line-preserving behavior is asserted for trivial dumpstate input; checkin parsing converts compact history syntax into both counters and slices.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_games.py`
Purpose: parser test for Android game intervention lists. Important symbols: table `android_game_intervention_list`, per-package columns for current mode and standard/perf/battery mode support/downscale/ANGLE/fps. Dependencies/integration: pure `TextProto` parser coverage. Risks/study notes: repeated `game_mode_info` entries are flattened into mode-specific columns, so mode-number mapping is a contract point.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_clients.py`
Purpose: parser/module tests for Winscope InputMethod client snapshots. Important symbols: module `android.winscope.inputmethod`, table `android_inputmethod_clients`, rich nested arg keys under `client.*`, and intrinsic raw-proto table `__intrinsic_inputmethod_clients`. Dependencies/integration: consumes `inputmethod_clients.textproto`. Risks/study notes: table rows are snapshot-like, timestamped states; deep arg-key naming stability matters for downstream SQL.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_manager_service.py`
Purpose: parser/module tests for InputMethodManagerService state snapshots. Important symbols: `android_inputmethod_manager_service`, arg keys such as `cur_client`, `cur_focused_window_name`, `cur_id`, `have_connection`, and `where`. Dependencies/integration: same Winscope inputmethod module, different table. Risks/study notes: values are stringified service state, so parser consumers should treat many columns as opaque text carried through args.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_service.py`
Purpose: parser/module tests for InputMethodService snapshots. Important symbols: `android_inputmethod_service`, nested args for `configuration`, `input_binding`, `last_computed_insets.*`, `soft_input_window.window_state`, and `where`. Dependencies/integration: same Winscope inputmethod module, backed by `inputmethod_service.textproto`. Risks/study notes: configuration strings are large opaque payloads; tests mostly ensure capture and surfacing rather than semantic parsing.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protolog.py`
Purpose: parser tests for ProtoLog message reconstruction and packet-loss handling. Important symbols: table `protolog` with columns `level`, `tag`, `message`, `location`, `stacktrace`; fixtures `protolog.textproto` and `protolog_packet_loss.textproto`. Dependencies/integration: verifies interned-string resolution, numeric formatting, percent escaping, and continued parsing after loss. Risks/study notes: output strings are strict goldens, so formatter behavior is part of the contract.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protovm_incremental_tracing.py`
Purpose: tests ProtoVM-based incremental tracing where transaction packets patch layer snapshots. Important symbols: table `surfaceflinger_layers_snapshot`, args `vsync_id` and `where`, and trace asset `protovm_incremental_tracing.textproto`. Dependencies/integration: parser/runtime feature test rather than a pure metric. Risks/study notes: visible assertions focus on patched timestamps plus persistence of untouched initial-state fields.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_shell_transitions.py`
Purpose: parser/module tests for shell transition protos, handlers, participants, and weird args-table cases. Important symbols: `window_manager_shell_transitions`, statuses `played/aborted/merged`, handler table `window_manager_shell_transition_handlers`, module `android.winscope.transitions`, and participant metadata/rect joins. Dependencies/integration: consumes several textproto fixtures and exercises both top-level rows and arg expansion. Risks/study notes: this is a dense contract surface: missing/partial lifecycle states, merge semantics, raw-proto preservation, and participant rect normalization are all asserted.

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_surfaceflinger_layers.py`
Purpose: parser/module tests for SurfaceFlinger layer snapshots, displays, layers, rect derivation, input rects, and raw-proto retention. Important symbols: tables `surfaceflinger_layers_snapshot`, `surfaceflinger_layer`, module tables `android_surfaceflinger_display`, `android_winscope_trace_rect`, `android_winscope_rect`, and many args like `screen_bounds.*`, `visibility_reason[*]`. Dependencies/integration: consumes `surfaceflinger_layers.textproto` and joins against Winscope geometry modules. Risks/study notes: one of the most schema-rich files in the set; it documents normalization rules for invalid bounds, group/depth assignment, visibility, spy windows, fill regions, display transforms, and placeholder/missing layers.
