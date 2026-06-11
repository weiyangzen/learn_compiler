## `sources/perfetto/src/trace_processor/metrics/sql/android/android_netperf.sql`
Builds a full Android network-performance proto from raw packet counters, networking slices, and CPU-frequency spans. Key objects are `rx_packets`, `tx_packets`, per-device/per-core traffic views, `net_rx_actions`/`net_tx_actions`/`ipi_actions`, `cpu_freq_view`, `cpu_freq_*_action_per_core`, and final `android_netperf_output`; dependencies include `counter`, `slice`, `track`, `EXTRACT_ARG`, `trace_end()`, `SPAN_LEFT_JOIN`, and `AndroidNetworkMetric_*` proto builders. Integration role is top-level netperf reporting with device traffic, GRO ratio, retransmission/kfree rates, and NET_RX/NET_TX runtime/frequency stats; risks/study notes: `SUBSTR(t.name, 13, 1)` only captures single-digit CPU ids, several scalar rate computations can return `NULL` or divide by empty totals, and short intervals are forcibly clamped to 10 ms.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_oom_adjuster.sql`
Consumes `android.oom_adjuster`’s `_oom_adjuster_intervals` and enriches each OOM-adjustment interval with `android_oom_adj_score_to_detailed_bucket_name`, then derives transition-count and duration aggregations. Important objects are `android_oom_adj_intervals_with_detailed_bucket_name`, `_oom_adj_events_with_src_bucket`, the three transition-count views, and final `android_oom_adjuster_output` using `AndroidOomAdjusterMetric_*` protos. It integrates as a summarizer of bucket transitions by process, globally, and by reason; risks/study notes: all logic depends on included module output shape, `LAG(bucket)` yields `NULL` for first-seen states, and process-level grouping uses `process_name` so name reuse can merge distinct processes.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_package_list.sql`
This is a thin serializer from `package_list` into `AndroidPackageList`. The only symbol is `android_package_list_output`, which wraps each row into `AndroidPackageList_Package(package_name, uid, version_code)` and emits a repeated `packages` field. Integration is straightforward metadata export; study note: there is no filtering, deduplication, or ordering here, so source-table quality directly determines output.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_powrails.sql`
Loads `android.power_rails`, converts rail timestamps from ns to ms, derives coarse average/total energy deltas per rail, and emits `AndroidPowerRails`. Core views are `power_rails_counters`, `avg_used_powers`, `power_rails_view`, and `android_powrails_output`; dependencies are `android_power_rails_counters` and `AndroidPowerRails_*` proto constructors. Integration role is whole-trace rail-energy reporting; risks/study notes: `avg_used_powers` only compares first/last samples per rail rather than averaging the full series, `power_rails_view` groups by `name` while selecting `ts` for ordering, and the `WITH RECURSIVE name` CTE is unused.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_proxy_power.sql`
Maps CPU-frequency spans onto scheduled thread runtime to approximate per-thread power in mA, with example usage embedded in comments. It depends on `android/android_cpu_agg.sql`, `android/power_profile_data.sql`, trace `metadata` for build fingerprint parsing, `cpu_freq_view`, `power_profile`, `sched`, `thread`, and `SPAN_LEFT_JOIN`; outputs are `device`, `power_view`, `sched_real_threads`, and virtual table `power_per_thread`. Integration role is helper infrastructure for downstream ad hoc power-cost queries; risks/study notes: device parsing assumes a specific fingerprint slash layout, `power_view` requires exact frequency/device matches in the profile table, and idle pseudo-threads are dropped intentionally.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_rt_runtime.sql`
Extracts realtime scheduler slices (`priority < 100`) from `sched_slice`, joins thread/process names, sorts by duration, and emits a compact `AndroidRtRuntimeMetric`. Important symbols are `rt_runtime_all` and `android_rt_runtime_output`, with final fields `max_runtime`, `over_5ms_count`, and the top 10 longest slices. Integration is a targeted RT-latency summary; risks/study notes: the metric only reports `thread.name` (`tname`), not process identity, and its thresholding/ordering are fixed in SQL.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_simpleperf.sql`
Summarizes simpleperf-derived counters and selected SLC urgent-read/write counters into `AndroidSimpleperfMetric`. Key views are `all_qurg2`, `non_zero_qurg2`, `simpleperf_event_raw`, `simpleperf_event_per_process`, `simpleperf_event_metric`, and final `android_simpleperf_output`; dependencies are `counters`, `thread`, `process`, string parsing with `INSTR`/`SUBSTR`, and `AndroidSimpleperfMetric_*` protos. Integration role is event aggregation by event/process/thread plus an `urgent_ratio`; risks/study notes: counter-name parsing assumes the `_tid..._cpu...` layout, `GLOB` approximates a regex in comments, and ratio fields can become `NULL` if source sums are absent.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_startup.sql`
This is the main Android startup metric orchestrator: it pulls in CPU info, startup base tables, TTID/TTFD, process metadata, multiple startup helper metrics, overlap helpers, and then constructs a very large `AndroidStartupMetric_Startup` proto per launch. Important local functions are `_is_spans_overlapping`, `zygote_fork_for_launch`, `report_fully_drawn_for_launch`, `get_long_slices_for_launch`, and `get_number_of_cpus`; `startup_view` and `android_startup_output` are the integration points. Risks/study notes: it is heavily dependent on included modules and naming conventions (`GLOB` patterns for slices), uses many scalar subqueries and hard-coded thresholds for slow-start heuristics, and mixes raw durations with derived heuristics, so missing source slices usually degrade fields to `NULL`/0 rather than failing loudly.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_surfaceflinger.sql`
Builds SurfaceFlinger metrics by composing three `frame_missed.sql` runs, discovering SurfaceFlinger thread tracks, pairing GPU-fence start/end slices, and emitting overall/per-display missed-frame statistics. Core objects are `surfaceflinger_track`, `gpu_waiting_start`, `gpu_waiting_end`, `gpu_waiting_span`, `display_ids`, `metrics_per_display`, and final `android_surfaceflinger_output`; dependencies are `process`, `thread`, `thread_track`, `slices`, and `AndroidSurfaceflingerMetric_*` protos. Risks/study notes: GPU-wait pairing assumes fence IDs and event ordering line up cleanly, only specific slice-name formats are recognized, and the missed-frame helper metrics assume one matching counter track per configured track name.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_sysui_notifications_blocking_calls_metric.sql`
Aggregates a fixed set of SystemUI notification-related main-thread slice names into count/min/max/total duration stats and serializes them to `AndroidSysUINotificationsBlockingCallsMetric`. The main table is `android_sysui_notifications_blocking_calls`, built from `slice`, `thread_track`, and `thread` with `thread.is_main_thread` and a handful of `GLOB` patterns; output is `android_sysui_notifications_blocking_calls_metric_output`. Integration role is targeted UI-jank triage; study note: coverage is intentionally narrow and name-based, so renamed trace sections disappear from the metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_trace_quality.sql`
Defines a minimal trace-quality check: whether any `sched` slice exceeds one week in duration. `android_trace_quality_failures` computes the boolean failure, and `android_trace_quality_output` serializes only failed checks into `AndroidTraceQualityMetric_Failure`. Integration is a guardrail metric; study note: current scope is intentionally tiny and only validates one obvious corruption case.

## `sources/perfetto/src/trace_processor/metrics/sql/android/codec_metrics.sql`
This is a large codec-analysis metric combining CPU usage, per-slice latency, codec-thread identification, and power-rail energy into `AndroidCodecMetrics`. Important dependencies are `android/android_cpu.sql`, `android/android_powrails.sql`, included CPU/slice helper modules, utility functions `extract_codec_string*`, static `trace_trait_table`, aggregation tables like `codec_slices`, `codec_slice_cpu_running`, `latency_codec_slices`, `cpu_cycles_runtime`, `codec_power_mw`, and final `codec_metrics_output`. Risks/study notes: matching is largely string-driven, several views group by coarse names while selecting `utid`/`upid` (`core_type_proto_per_thread_name`, `android_codec_process`) which can be nondeterministic if multiple matching threads exist, binder thread names are collapsed to `"binder"`, and the `FULL JOIN` on normalized slice/process/thread names can leave partially populated rows.

## `sources/perfetto/src/trace_processor/metrics/sql/android/composer_execution.sql`
A templated helper that reduces HWC per-frame execution to a single duration and validation mode by looking at `HwcPresentOrValidateDisplay`, `HwcValidateDisplay`, and the immediate next `HwcPresentDisplay` on the same display. Key outputs are `raw_hwc_function_spans` and templated `{{output}}`; dependencies are `slice`, `LEAD`, string splitting, and caller-supplied `{{output}}`. Integration role is reusable HWC timing logic for other metrics; risks/study notes: it only inspects the next slice, so unexpected interleaving can misclassify or zero out execution time.

## `sources/perfetto/src/trace_processor/metrics/sql/android/composition_layers.sql`
A templated helper that turns a layer-count counter track into timestamped `(display_id, value)` rows using `LAG(ts)` as segment start. Inputs are `counter` and `process_counter_track` filtered by `{{track_name}}*`; output is templated `{{output}}`. Integration role is shared display/composition preprocessing; risks/study notes: display parsing depends on parentheses in `name`, and the first sample is dropped because `ts IS NOT NULL` after `LAG`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/counter_span_view_merged.sql`
Creates a merged span view for a named counter, intentionally ignoring whether the counter came from a global or process-specific track and coalescing temporally adjacent identical values. The templated output `{{table_name}}_span` depends on `counter`, `counter_track`, `LAG`, `LEAD(trace_end())`, and caller-supplied `{{counter_name}}`. Integration role is helper normalization for downstream span statistics; risks/study notes: it discards track/process identity and assumes name alone is enough.

## `sources/perfetto/src/trace_processor/metrics/sql/android/cpu_info.sql`
Loads `power_profile_data.sql`, maps cluster IDs to core-type labels, filters `power_profile` by build fingerprint, and derives `core_cluster_per_cpu`, `core_type_per_cpu`, and `cpu_cluster_power`. Important symbols are `cluster_core_type`, `device_power_profile`, and the three derived views; dependency is the static `power_profile` table plus `metadata`. Integration role is shared CPU-topology/power metadata for startup, codec, and other CPU-aware metrics; risks/study notes: matching is substring-based on build fingerprint, and core-type mapping is hard-coded to three cluster labels.

## `sources/perfetto/src/trace_processor/metrics/sql/android/display_metrics.sql`
Aggregates several display-health signals: duplicate frames (`SAME_FRAME`), DPU/DDIC underruns from counters and slices, panel refresh-rate spans from `panel_fps`, and `DisplayPowerController#updatePowerState` runtime. Key views are `same_frame`, `duplicate_frames_logged`, `dpu_underrun_detail`, `dpu_underrun`, `ddic_underrun_detail`, `non_repeated_panel_fps`, `panel_fps_spans`, `update_power_state_stats`, and `display_metrics_output`. Integration role is broad display diagnostics; risks/study notes: “old” and “new” DPU underrun sources are unioned then the max is taken, panel-FPS stats only observe value changes, and trace naming differences directly affect coverage.

## `sources/perfetto/src/trace_processor/metrics/sql/android/frame_missed.sql`
Templated helper for SurfaceFlinger-style missed-frame counters. It computes spans from successive counter timestamps on `process_counter_track` matching `{{track_name}}*`, extracts `display_id` from the counter name suffix, and writes templated `{{output}}` with `display_id`, `ts`, `dur`, and `value`. Study note: it intentionally does not partition `LAG` by track because it assumes only one matching track exists.

## `sources/perfetto/src/trace_processor/metrics/sql/android/g2d.sql`
A small orchestrator that runs `g2d_duration.sql` twice for `sw` and `hw`, then wraps the two metric rows into `G2dMetrics`. Main integration symbols are `g2d_sw_duration_metric`, `g2d_hw_duration_metric`, and `g2d_output`. Study note: all real work lives in the templated helper; this file is only composition.

## `sources/perfetto/src/trace_processor/metrics/sql/android/g2d_duration.sql`
Templated G2D duration extractor over `g2d_frame_{{g2d_type}}*` counters. It builds raw spans (`raw_g2d_*_spans`), valid active spans (`g2d_*_spans`), anomaly rows (`g2d_*_errors`), per-track instances (`g2d_*_instances`), and final `{{output_table}}` proto. Integration role is reusable frame-duration/error summarization for hardware/software G2D; risks/study notes: correctness depends on clean 0/1 counter transitions, and error logic explicitly flags repeated 1s or repeated 0 edges.

## `sources/perfetto/src/trace_processor/metrics/sql/android/global_counter_span_view.sql`
Creates a span view for a global counter track with no dimensions other than name, using `_counter_track_is_only_name_dimension` from `counters.global_tracks`. The templated output `{{table_name}}_span` emits `ts`, `dur`, and `{{table_name}}_val` from `counter`/`counter_track`. Integration role is a stricter alternative to merged counter-span helpers; study note: it will intentionally ignore tracks with extra dimensions.

## `sources/perfetto/src/trace_processor/metrics/sql/android/gpu_counter_span_view.sql`
A simple templated span view for GPU counter tracks. It joins `counter` to `gpu_counter_track`, partitions by `track_id`, emits `gpu_id`, and exposes the named value as `{{table_name}}_val`. Integration role is reusable GPU counter normalization; risk: rows with `gpu_id IS NULL` are dropped.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/android_jank_cuj_init.sql`
This is the orchestration entrypoint for CUJ/jank analysis. It runs process metadata, base CUJ discovery, thread/slice extraction, CUJ boundary derivation, frame construction, generic CUJ slice extraction, query helpers, and post-CUJ counter matching via a chain of `RUN_METRIC`/`INCLUDE PERFETTO MODULE` calls. Integration role is setup/bootstrap rather than direct metric output; study note: the visible value is the dependency graph it establishes.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs.sql`
This file is a thin adapter that only includes `android.cujs.base` to expose the `android_jank_cuj` base table. Integration role is namespace normalization for callers expecting this path. Study note: there is no local transformation logic here.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs_boundaries.sql`
Computes CUJ boundaries and per-frame boundaries across app main/render threads and SurfaceFlinger threads, using CUJ markers, frame timelines, `doFrame`/`DrawFrame` slices, and several fallback heuristics. Important tables are `android_jank_cuj_vsync_boundary`, `android_jank_cuj_main_thread_frame_boundary`, `android_jank_cuj_boundary`, `android_jank_cuj_sf_main_thread_frame_boundary`, and the related `*_cuj_boundary` tables; dependencies include `_android_jank_cuj_do_frames`, `expected_frame_timeline_slice`, `actual_frame_timeline_slice`, and slices extracted earlier. Risks/study notes: this file contains clock-drift guards and missing-timeline fallbacks, so it is heuristic by design; the frame-boundary logic deliberately shifts starts using previous-frame end to avoid overlaps.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/frames.sql`
Builds frame-level app and SurfaceFlinger CUJ tables by joining CUJ vsync boundaries, actual/expected frame timelines, callback-miss info, and previously extracted frame/slice metadata. Core outputs are `android_jank_cuj_frame_timeline`, `android_jank_cuj_layer_name`, `android_jank_cuj_frame`, and `android_jank_cuj_sf_frame`; dependencies include `android.frames.jank_type`, `android.frames.timeline`, and prior CUJ-boundary tables. Integration role is the canonical per-frame jank dataset; risks/study notes: layer filtering depends on `layer_id` and `layer_name` formatting, expected duration falls back to a hard-coded ~60 Hz budget, and “missed” booleans are aggregated across layers.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/counters.sql`
Matches post-CUJ counters back to the correct CUJ window, avoiding accidental capture from the next CUJ of the same name. The main output is `android_jank_cuj_counter_metrics`, using `_android_jank_cuj_counter_value` and `_android_cuj_missed_vsyncs_for_callback` from included CUJ modules plus heuristics around `ts_earliest_allowed_counter` and `ts_end_next_cuj`. Integration role is to align FrameTracker/statsd-style counters with CUJ records; study note: process-specific exceptions (`com.android.*`, Nexus Launcher) are baked into the time-window heuristic.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_base.sql`
Defines named CUJ table sets and helper functions that return the slice/frame/boundary table names for those sets, then exposes a slice-overlap predicate. Important objects are `android_jank_cuj_table_set`, the four lookup functions, and `android_jank_cuj_slice_overlaps`. Integration role is shared indirection for query-generation helpers; risk/study note: `android_jank_cuj_slice_overlaps` references `$ts_dur`, which is not one of its declared parameters and looks like a typo/bug in the fallback overlap clause.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_frame_slice.sql`
A templated CUJ query generator that trims arbitrary relevant slices to per-frame boundaries and emits both flat and aggregated views. Main outputs are `{{table_name_prefix}}_query_slice`, `{{table_name_prefix}}_slice_in_frame`, and `{{table_name_prefix}}_slice_in_frame_agg`; dependencies are caller-supplied table names and `android_jank_cuj_slice_overlaps`. Integration role is reusable frame-correlation machinery for manual jank investigations; study note: it expects the relevant slice table to share CUJ identifiers and IDs with one of the canonical CUJ slice tables.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/query_functions.sql`
Wraps the templated query generator in two SQL functions: `android_jank_correlate_frame_slice_impl` and a defaulted `android_jank_correlate_frame_slice`. It depends on `RUN_METRIC` side effects plus the table-set lookup functions from `query_base.sql`, and returns a human-readable string indicating the generated table names. Integration role is user-facing convenience for ad hoc CUJ/frame analysis; study note: the returned string is informational, while the real output is the created tables/views.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_slices.sql`
Discovers the app and SurfaceFlinger slices/fences relevant to CUJ frame analysis, including `doFrame`, `DrawFrame`, HWC release, GPU completion, SF `commit`/`composite`/`onMessageInvalidate`, and `REThreaded::drawLayers`. Important helpers are `vsync_from_name`, `gpu_completion_fence_id_from_name`, `find_android_jank_cuj_sf_main_thread_slice`, and tables such as `android_jank_cuj_do_frame_slice`, `android_jank_cuj_draw_frame_slice`, `android_jank_cuj_gpu_completion_slice`, `android_jank_cuj_sf_root_slice`, and `android_jank_cuj_sf_draw_layers_slice`. Risks/study notes: almost all matching is based on exact slice-name formats and embedded IDs, malformed/nested `doFrame` slices are explicitly filtered, and several dependencies (`_android_jank_cuj_do_frames`, `_android_jank_cuj_app_sf_frame_timeline_match`) are expected from prior modules.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_threads.sql`
Resolves per-CUJ app threads (main/UI, GPU completion, HWC release) and SurfaceFlinger threads/processes needed by later CUJ metrics. Core tables/functions are `android_jank_cuj_main_thread`, `android_jank_cuj_gpu_completion_thread`, `android_jank_cuj_hwc_release_thread`, `android_jank_cuj_sf_process`, `android_jank_cuj_sf_main_thread`, `android_jank_cuj_sf_thread`, `android_jank_cuj_sf_gpu_completion_thread`, and `android_jank_cuj_sf_render_engine_thread`. Integration role is thread discovery; study note: thread selection is partly structural (`is_main_thread`) and partly name/module driven.

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/slices.sql`
Materializes broad CUJ-bounded slice tables for app threads, app main/render threads, SurfaceFlinger threads, SurfaceFlinger main thread, and SurfaceFlinger RenderEngine. Key outputs are `android_jank_cuj_slice`, `android_jank_cuj_main_thread_slice`, `android_jank_cuj_render_thread_slice`, `android_jank_cuj_sf_slice`, `android_jank_cuj_sf_main_thread_slice`, and `android_jank_cuj_sf_render_engine_slice`; dependencies are previously computed CUJ boundaries plus `thread`, `thread_track`, and `slice`. Integration role is providing reusable slice domains for later queries; study note: the joins intentionally keep slices that started before a boundary but overlap it, to analyze frame-start delays.

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_class_stats.sql`
Builds per-process, per-sample Java heap class aggregations from `android_heap_graph_class_aggregation` and joins process metadata. Important CTEs are `heap_class_stats_count_protos` and `heap_class_stats_sample_protos`; final output is `java_heap_class_stats_output` using `JavaHeapClassStats_*` protos. Integration role is class-level heap graph export; study note: grouping granularity is `(upid, graph_sample_ts)` and everything else is proto packing.

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_histogram.sql`
Constructs Java heap histograms by class and a derived “special class” category tree, then serializes per-process samples. Main objects are `android_special_classes`, `heap_obj_histograms`, two proto-building CTEs, and `java_heap_histogram_output`; dependencies include `android.memory.heap_graph.class_relationship`, `heap_graph_object`, `heap_graph_class`, and process metadata. Integration role is histogram-style object-count/size reporting; risks/study notes: category assignment is ancestor-name based, and the metric uses KB units with reachability tracked separately.

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_stats.sql`
Packages high-level heap-graph sample stats from `android_heap_graph_stats` into `JavaHeapStats`. Important symbols are the included heap-graph module, `heap_graph_sample_protos`, and `java_heap_stats_output`; fields include heap sizes, object counts, reachable subsets, OOM score, and selected RSS/swap values. Integration role is lightweight per-sample heap-summary export; study note: `process_uptime` is converted from ns to ms with `cast_int!`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/mem_stats_priority_breakdown.sql`
Templated helper that groups an existing `{{table_name}}_by_oom_span` dataset by process and coarse OOM-priority bucket. It emits `{{table_name}}_by_priority_stats` and `{{table_name}}_by_priority_stats_proto` using a fixed threshold ladder from `native` through `cached` and `AndroidMemoryMetric_Counter(min,max,avg)`. Integration role is reusable memory-summary bucketing; study note: priority buckets are hard-coded to Android `oom_score_adj` ranges.

## `sources/perfetto/src/trace_processor/metrics/sql/android/network_activity_template.sql`
A templated network-activity aggregator that turns raw packet spans into coarser “interface active” windows separated by `idle_ns`. It depends on `android.network_packets` and caller-supplied `{{view_name}}`, `{{group_by}}`, `{{filter}}`, `{{idle_ns}}`, and `{{quant_ns}}`; pipeline stages are `quantized`, `with_last`, and `with_group`. Integration role is reusable activity estimation for higher-level networking metrics; risks/study notes: behavior is sensitive to quantization choice and treats the network as active for an added trailing `idle_ns`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/p_state.sql`
Combines scheduler/frequency data with `cpuidle` counters to report CPU p-state occupancy over an arbitrary interval. Key objects are `p_state_cpu_idle_counter`, virtual table `p_state_sched_freq_idle`, and function `p_state_over_interval(start_ns, end_ns)`; dependency is `android/android_cpu_agg.sql` for `cpu_freq_sched_per_thread`. Integration role is interval-based CPU frequency/idle analysis; study note: raw `4294967295` idle values are normalized to `-1`, and only rows with `freq_khz > 0` are returned.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_drain_in_watts.sql`
Defines a static mapping from power counter names to subsystems and derives per-sample average power drain (`drain_w`) from cumulative energy counters. Important objects are `power_counters` and `drain_in_watts`, using `LEAD` over each `track_id` and basic overflow handling. Integration role is generic power-counter normalization; risks/study notes: overflow handling intentionally underestimates drain between wrap points, and the subsystem mapping is name-based and incomplete by construction.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data.sql`
Defines the shared `power_profile(device,cpu,cluster,freq,power)` table and populates it by running device-specific SQL fragments. This is central static configuration consumed by `cpu_info.sql`, `android_proxy_power.sql`, and any metric joining observed `cpufreq` values to power. Study note: exact device/frequency coverage is only as complete as the listed imports; in the visible subset, `sailfish.sql` exists but is not loaded here.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/barbet.sql`
Static DVFS power-profile dataset for device `barbet`, inserting per-CPU `(cluster,freq,power)` rows into `power_profile`. Integration is indirect via `power_profile_data.sql` consumers such as CPU-info and proxy-power metrics. Study note: the file encodes topology explicitly (CPUs 0-5 cluster 0, CPU 6 cluster 1, CPU 7 cluster 2), so joins require exact device/frequency matches.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/bluejay.sql`
Static `power_profile` data for device `bluejay`, with little/mid/big cluster frequency-power points for CPUs 0-7. Its role is configuration-only, feeding device-specific power joins elsewhere. Risk/study note: any cpufreq bin absent here will fail to join to a power estimate.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/blueline.sql`
Static `power_profile` inserts for `blueline`, mapping CPUs 0-3 to cluster 0 and CPUs 4-7 to cluster 1 with many frequency bins. Integration is the shared power-profile lookup path. Study note: this dataset is highly granular on big-cluster frequencies compared with some other devices.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/bonito.sql`
Static power-profile rows for `bonito`, with CPUs 0-5 in cluster 0 and CPUs 6-7 in cluster 1. Integration is identical to other device fragments: it only populates `power_profile`. Study note: frequencies/power values are sparse and device-specific, so portability is intentionally low.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/bramble.sql`
Static `power_profile` dataset for `bramble`, using cluster layout 0/1/2 across CPUs 0-7. This feeds any metric that resolves build fingerprint and cpufreq to a power estimate. Study note: values mirror the `barbet`/`redfin` style layout visible in this subset.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/coral.sql`
Static `power_profile` data for `coral`, with cluster 0 on CPUs 0-3, cluster 1 on CPUs 4-6, and cluster 2 on CPU 7. Integration is configuration-only. Risk/study note: the asymmetric cluster assignment means downstream logic must not assume equal CPU counts per cluster.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/crosshatch.sql`
Static `power_profile` rows for `crosshatch`, structurally similar to `blueline` with CPUs 0-3 in cluster 0 and 4-7 in cluster 1. It only contributes lookup data for later joins. Study note: since it is plain `INSERT OR REPLACE`, later loads could overwrite duplicate keys if present.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/flame.sql`
Static DVFS power-profile dataset for `flame`, using clusters 0/1/2 across CPUs 0-7. Integration is via `power_profile_data.sql` and exact device/frequency matching in consumers. Study note: it resembles `coral` in structure and is meant as static calibration data, not computed data.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/marlin.sql`
Static `power_profile` inserts for `marlin`, covering CPUs 0-1 in cluster 0 and CPUs 2-3 in cluster 1. Integration is power lookup for older device traces. Study note: this is a 4-CPU profile, unlike most newer 8-core device fragments in the subset.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/oriole.sql`
Static `power_profile` dataset for `oriole`, with clusters 0/1/2 across CPUs 0-7. It exists purely to support later exact joins from build fingerprint and `cpufreq`. Study note: the frequency bins and values match the same general shape as `raven`/`bluejay`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/raven.sql`
Static per-device DVFS power profile for `raven`, again spanning clusters 0/1/2 over CPUs 0-7. Integration is identical to the other device fragments. Study note: the dataset is effectively configuration, so there is no local control flow or validation.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/redfin.sql`
Static `power_profile` rows for `redfin`, with CPUs 0-5 in cluster 0, CPU 6 in cluster 1, and CPU 7 in cluster 2. It feeds proxy-power and CPU-info calculations after device matching. Study note: exact frequency coverage matters because `JOIN power_profile` is equality-based.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/sailfish.sql`
Static power-profile dataset for `sailfish`, a 4-CPU older-device profile with CPUs 0-1 in cluster 0 and 2-3 in cluster 1. In the visible subset it is standalone configuration, but unlike neighboring fragments it is not imported by `power_profile_data.sql`. Study note: that makes it visible-but-unused unless loaded elsewhere outside this prompt.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/sargo.sql`
Static `power_profile` data for `sargo`, with CPUs 0-5 in cluster 0 and CPUs 6-7 in cluster 1. Integration is the same configuration path as `bonito`. Study note: it is another exact-match lookup table, not a derived model.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/shusky.sql`
This fragment is broader than its filename suggests: it inserts `power_profile` data for both `shiba` and `husky`, including 9 CPUs (0-8) and clusters 0/1/2. Integration is still static configuration, but this file extends coverage to newer devices with an extra high-performance CPU. Study note: the filename-to-device-name mismatch is important when tracing how a build fingerprint should match loaded profiles.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/sunfish.sql`
Static `power_profile` dataset for `sunfish`, mapping CPUs 0-5 to cluster 0 and CPUs 6-7 to cluster 1. It serves only as calibration data for downstream power joins. Study note: compared with many other fragments, this one has fewer frequency bins on big CPUs.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/taimen.sql`
Static DVFS power-profile rows for `taimen`, with CPUs 0-3 in cluster 0 and 4-7 in cluster 1. Integration is configuration-only through `power_profile`. Study note: it has very dense big-cluster frequency coverage, which makes it useful for exact cpufreq joins if the trace uses the same bins.

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/walleye.sql`
Static `power_profile` dataset for `walleye`, closely mirroring `taimen` with clusters 0 and 1 across CPUs 0-7. Role and risks are the standard ones for these fragments: exact string/frequency matching and no internal validation. Study note: this file is one of the device datasets actually loaded by `power_profile_data.sql`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_counter_span_view.sql`
Templated helper that converts per-process counters into spans, extending the last sample to either process `end_ts` or `trace_end()`. It emits `{{table_name}}_span(ts,dur,upid,{{table_name}}_val)` from `counter` joined to `process_counter_track`; configuration comes from `{{table_name}}` and `{{counter_name}}`. Integration role is reusable process-scoped counter normalization; study note: it explicitly filters to `upid IS NOT NULL`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_mem.sql`
Builds reusable per-process memory spans and OOM-scored joins from included Android/Linux memory modules plus process OOM score data. Important outputs are `anon_rss_span`, `file_rss_span`, `shmem_rss_span`, `swap_span`, `anon_and_swap_span`, `rss_and_swap_span`, `java_heap_span`, and virtual joins like `*_by_oom_span`; dependencies include `android.memory.process`, `linux.memory.process`, `android/process_oom_score.sql`, and templated `process_counter_span_view.sql` for Java heap. Integration role is shared memory plumbing for later aggregated/unaggregated memory metrics; study note: Java heap is optional and only present if the `Heap size (KB)` counter exists.

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_metadata.sql`
Wraps the included `android.process_metadata` module with compatibility aliases and helper functions. Key symbols are `process_metadata_table`, `process_metadata_proto(upid)`, `process_metadata`, and `is_process_debuggable(process_name)`; final protos include name, UID/user info, PID, kernel-task flag, and optional package metadata. Integration role is common process-enrichment infrastructure used by many Android metrics; study note: `is_process_debuggable` returns the first matching process name, so name collisions are possible.

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_oom_score.sql`
Normalizes `oom_score_adj` process counters into time spans. The single output `oom_score_span` joins `counter` to `process_counter_track`, partitions by `track_id`, computes `dur` with `LEAD(..., trace_end() + 1)`, and exposes `oom_score_val` as `INT`. Integration role is base input for OOM-priority memory breakdowns and joins; study note: it only uses rows with non-null `upid`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_unagg_mem_view.sql`
Templated helper that converts an existing `{{table_name}}_by_oom_span` table into per-process repeated unaggregated samples. It emits `{{table_name}}_unagg_values`, packing `(ts, oom_score, value)` into `AndroidMemoryUnaggregatedMetric_Value`. Integration role is proto packaging for raw memory timelines; study note: it assumes the upstream span join already exists and is correctly named.

## `sources/perfetto/src/trace_processor/metrics/sql/android/profiler_smaps.sql`
Aggregates `profiler_smaps` rows by `(ts, upid, path)`, joins process metadata, and emits a `ProfilerSmaps` proto with per-process repeated mappings. Important CTEs are `base_stat_counts` and `mapping_protos`, and output is `profiler_smaps_output`. Integration role is sampled smaps export; risks/study notes: grouping by `path` collapses distinct VMAs with the same path at a timestamp, which is usually desired here but loses lower-level segmentation.

## `sources/perfetto/src/trace_processor/metrics/sql/android/span_view_stats.sql`
Templated helper for aggregated span statistics. It computes `{{table_name}}_delta` as the maximum rise above the historical minimum per process, then `{{table_name}}_stats` with min/max/time-weighted avg/max-delta, and finally `{{table_name}}_stats_proto` as `AndroidMemoryMetric_Counter`. Integration role is reusable memory-counter summarization; study note: `delta` is not end-minus-start but max excursion from the running minimum.
