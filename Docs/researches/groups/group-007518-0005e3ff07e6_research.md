## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.cc`
Purpose: converts parsed systrace tracepoints into Perfetto storage objects: slices, async slices, instants, counters, and a few Android-specialized tracks.

Important symbols/configuration: `ParsePrintEvent`, `ParseZeroEvent`, `ParseKernelTracingMarkWrite`, and the central `ParseSystracePoint`; cached string IDs `lmk_id_`, `cookie_id_`, `utid_id_`, `end_utid_id_`; special handling for phases `B/E/S/F/I/N/G/H/C`.

Dependencies/integration: writes through `ProcessTracker`, `TrackTracker`, `TrackCompressor`, `SliceTracker`, `EventTracker`, `StatsTracker`, and `TraceStorage`; depends on `systrace_utils::ParseSystraceTracePoint` from the header.

Risks: semantics for `tgid==0` and counter events are intentionally non-uniform; async `S/F` uses legacy unnestable behavior for Android compatibility; LMK, `ScreenState`, and `battery_stats.*` are promoted to dedicated tracks, so downstream SQL likely depends on these names and track blueprints.

Study notes: this is the policy layer after string parsing; comments explain historical Android quirks and are important to preserve if changing counter/process attribution.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser.h`
Purpose: declares the systrace parser and inlines the wire-format parser for individual `B|tgid|name`-style trace marker strings.

Important symbols/configuration: `systrace_utils::SystraceParseResult`, `SystraceTracePoint`, factory helpers `B/E/C/S/F/I/N/G/H`, and inline `ParseSystraceTracePoint`; `SystraceParser::GetOrCreate` stores the parser inside `TraceProcessorContext`.

Dependencies/integration: uses `base::StringView`, string conversion helpers, `TraceProcessorContext`, and `TraceStorage` string IDs; parser output feeds `systrace_parser.cc`.

Risks: inline parser accepts some permissive variants, notably bare `E` and two `H` forms; unsupported `trace_event_clock_sync:` is deliberately ignored rather than treated as failure.

Study notes: the header contains the actual textual grammar for systrace markers, so it is the best entry point for understanding accepted event forms.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser_unittest.cc`
Purpose: unit-tests the string-level systrace tracepoint parser.

Important symbols/configuration: `ParseSystraceTracePoint` coverage for malformed input, empty names, ignored Chromium category suffixes, `trace_event_clock_sync`, and async track phases `G/H`.

Dependencies/integration: tests only `systrace_utils` parsing helpers, not storage integration.

Risks: coverage is strong for syntax but not for semantic handling in `ParseSystracePoint`; if parser grammar changes, these tests are the contract.

Study notes: useful corpus of accepted and rejected examples; especially clarifies `H|123|track|456` vs `H|123|track|event|456`.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.cc`
Purpose: chunked reader for full systrace text or HTML traces, extracting lines, tokenizing them, clock-normalizing timestamps, and feeding the sorter.

Important symbols/configuration: `SystraceLineSink`, `SplitOnSpaces`, `IsProcessDumpShortHeader`, `IsProcessDumpLongHeader`, `IsCpusHeaderLine`, and `SystraceTraceParser::Parse`; parse states distinguish HTML wrapper, trace section, process dump, cgroup dump, and end-of-trace.

Dependencies/integration: uses `SystraceLineTokenizer`, `SystraceLineParser`, `TraceSorter`, `ClockTracker`, `ProcessTracker`, and `StatsTracker`; process dump lines enrich thread/process metadata.

Risks: `state_ == kBeforeParse` dereferences `partial_buf_[0]` after header stripping, so correctness assumes the buffer is non-empty once this point is reached; HTML/process-dump parsing is line-based and intentionally partial.

Study notes: this file is the transport/container parser, not the marker parser; it also imports process metadata from systrace HTML dumps, which later metrics may rely on.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.h`
Purpose: declares the chunked systrace trace reader state machine.

Important symbols/configuration: `ParseState` enum, `partial_buf_` for cross-chunk reassembly, tokenizer/parser members, and sorter stream.

Dependencies/integration: implements `ChunkedTraceReader`; tied to trace sorting and the systrace line parser stack.

Risks: stateful parsing means bugs can depend on chunk boundaries; `OnPushDataToSorter` and `OnEventsFullyExtracted` are no-ops, so flushing relies on surrounding infrastructure.

Study notes: compact declaration; most behavior lives in `.cc`.

## `sources/perfetto/src/trace_processor/iterator_impl.cc`
Purpose: implements iterator lifecycle bookkeeping around SQL query execution, especially SQL stats timing.

Important symbols/configuration: destructor records query end time; `RecordFirstNextInSqlStats` timestamps the first `Next()` call; `Iterator` public wrapper forwards to `IteratorImpl`.

Dependencies/integration: touches `TraceProcessorImpl`, `TraceStorage` SQL stats, `PerfettoSqlConnection::ExecutionResult`, and wall-clock timing utilities.

Risks: SQL timing depends on iterator destruction and first `Next()` usage; abandoned iterators could skew stats until destruction.

Study notes: tiny file; most iterator semantics are in the header inline methods.

## `sources/perfetto/src/trace_processor/iterator_impl.h`
Purpose: defines the concrete SQL result iterator backing the public `trace_processor::Iterator`.

Important symbols/configuration: inline `Next`, `Get`, `GetColumnName`, `Status`, `ColumnCount`, `StatementCount`, `StatementCountWithOutput`, `LastStatementSql`; `ScopedTraceProcessor` prevents double query-end recording across moves.

Dependencies/integration: directly uses SQLite C API for column decoding and `PerfettoSqlConnection` execution results.

Risks: `Get` assumes `result_.ok()` and mirrors SQLite dynamic typing; `Next` has non-obvious first-call semantics due to multi-statement support and preserved API compatibility.

Study notes: header comments explain why the iterator API is slightly awkward compared with standard C++ iterators.

## `sources/perfetto/src/trace_processor/metrics/BUILD.gn`
Purpose: GN build definition for C++ metric infrastructure and its tests.

Important symbols/configuration: `perfetto_cc_proto_descriptor` targets for metrics descriptors; `source_set("metrics")`; public dependency on generated amalgamated SQL metrics header and descriptor utilities; guarded by `assert(enable_perfetto_trace_processor_sqlite)`.

Dependencies/integration: binds C++ metrics engine to proto descriptors, SQLite, Perfetto SQL engine, and generated SQL metric bundles.

Risks: build shape assumes SQLite-enabled trace processor; descriptor generation is a hard dependency for metric proto construction.

Study notes: this is the bridge from raw SQL metric sources to compiled trace processor metric support.

## `sources/perfetto/src/trace_processor/metrics/metrics.cc`
Purpose: core implementation for SQL-to-proto metric construction, repeated-field aggregation, SQL helper functions, metric execution, and final metric proto assembly.

Important symbols/configuration: `ValidateSingleNonEmptyMessage`, `ProtoBuilder`, `RepeatedFieldBuilder`, `TemplateReplace`, SQL functions `NullIfEmpty`, `BuildProto`, `RunMetric`, `UnwrapMetricProto`, `RepeatedField`, and top-level `ComputeMetrics`.

Dependencies/integration: heavily depends on descriptor metadata, protozero builders/decoders, SQLite UDF wrappers, `PerfettoSqlConnection`, and `SqlMetricFile` definitions.

Risks: proto typing is strict and errors surface at runtime; `TemplateReplace` is a simple `{{name}}` substitution with no escaping; `RunMetric` executes SQL text after substitution, so metric files are trusted code; `ComputeMetrics` expects output tables with exactly one blob column and at most one row.

Study notes: this is the most important file for understanding how SQL metrics become binary metric protos and how nested/repeated proto values are transported through SQLite as blobs.

## `sources/perfetto/src/trace_processor/metrics/metrics.h`
Purpose: declarations for metric file metadata, proto builders, SQLite metric helper functions, and `ComputeMetrics`.

Important symbols/configuration: `SqlMetricFile`, `ProtoBuilder`, `RepeatedFieldBuilder`, `TemplateReplace`, SQLite function structs, and the `ComputeMetrics` API.

Dependencies/integration: couples descriptor utilities, protozero, `PerfettoSqlConnection`, and SQLite function bindings.

Risks: `SqlMetricFile` requires consistent `proto_field_name`/`output_table_name` pairing; repeated-field encoding depends on `ProtoBuilderResult` wrapper conventions matching the `.cc` implementation.

Study notes: good map of the metric subsystem surface area before diving into implementation.

## `sources/perfetto/src/trace_processor/metrics/metrics_unittest.cc`
Purpose: unit-tests templating and proto-building behavior for metrics.

Important symbols/configuration: tests for `TemplateReplace`, primitive fields, nested messages, repeated fields, null/empty repeated behavior, and enum handling by integer or string name.

Dependencies/integration: uses synthetic `DescriptorPool`/`ProtoDescriptor` objects rather than full generated descriptors.

Risks: tests cover builder semantics well but not `RunMetric` execution or end-to-end SQL metric computation.

Study notes: valuable for understanding the blob-wrapped `ProtoBuilderResult` convention and supported type mappings.

## `sources/perfetto/src/trace_processor/metrics/sql/BUILD.gn`
Purpose: groups SQL metric source files and generates the amalgamated header consumed by C++ metrics code.

Important symbols/configuration: `perfetto_sql_source_set("misc_sql")` and `perfetto_amalgamated_sql_header("gen_amalgamated_sql_metrics")`; includes Android, Chrome, common, experimental, and WebView SQL bundles.

Dependencies/integration: the generated header becomes a public dependency of the C++ `metrics` source set.

Risks: amalgamation means SQL module naming/path conventions matter; adding/removing source sets affects compiled-in metric inventory.

Study notes: this is build-time packaging, not runtime logic.

## `sources/perfetto/src/trace_processor/metrics/sql/android/BUILD.gn`
Purpose: enumerates Android SQL metric sources compiled into the metrics bundle.

Important symbols/configuration: large `perfetto_sql_source_set("android")` list; includes top-level metrics, helper SQL, jank submodules, startup helpers, power profiles, and repeated templated SQL files.

Dependencies/integration: file list is effectively the Android metric registry reachable by `RUN_METRIC`.

Risks: duplicate `process_counter_span_view.sql` entry suggests mild maintenance drift; path correctness is critical because `RUN_METRIC` resolves by path string.

Study notes: useful inventory of available Android metrics and helper scripts.

## `sources/perfetto/src/trace_processor/metrics/sql/android/ad_services_metric.sql`
Purpose: emits `AdServicesMetric` from selected latency slices.

Important symbols/configuration: helper function `GET_LATENCY(tag)` returns longest matching slice duration in ms; builds repeated proto fields for UI, App Set ID, Ad ID, and ODP metrics.

Dependencies/integration: depends on `slices` table and proto-constructor SQL functions like `AdServicesMetric(...)` and `RepeatedField(...)`.

Risks: uses `ORDER BY dur DESC LIMIT 1`, so only worst-case latency per tag is reported; silent `NULL` propagation if slices are absent.

Study notes: compact example of direct slice-name-to-proto mapping.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_anomaly.sql`
Purpose: computes Binder throughput anomaly summaries per process.

Important symbols/configuration: includes `android.binder`; builds per-second rolling counts with window functions over `android_binder_txns`; outputs incoming/outgoing max count per second as repeated process anomalies.

Dependencies/integration: relies on module-provided `android_binder_txns` schema and metric proto constructors.

Risks: uses 1-second range windows on timestamps; meaning depends on clock density and ordering in source table.

Study notes: good example of anomaly extraction from transactional modules via SQL windowing.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_anr.sql`
Purpose: serializes ANR rows from `android_anrs` into `AndroidAnrMetric`.

Important symbols/configuration: includes `android.anrs`; output contains repeated ANR entries with process, pid, subject, error id, and timestamp.

Dependencies/integration: entirely depends on upstream module populating `android_anrs`.

Risks: no aggregation or filtering; completeness and schema stability come from the imported module.

Study notes: thin wrapper metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_auto_multiuser.sql`
Purpose: outputs an Android Automotive multiuser metric with switch timing and previous-user resource usage.

Important symbols/configuration: includes `android.auto.multiuser` and `time.conversion`; constructs repeated `EventData` with nested `UserData`, converting durations to ms.

Dependencies/integration: depends on module table `android_auto_multiuser_timing_with_previous_user_resource_usage`.

Risks: assumes module exposes all required columns; resource numbers are passed through without local sanity checks.

Study notes: demonstrates nested proto construction with module-derived rows.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_batt.sql`
Purpose: computes battery-related aggregates, merged wakelock spans, screen-state/suspend joins, power averages, charge-based power estimate, and serializes `AndroidBatteryMetric`.

Important symbols/configuration: includes battery/suspend/counter interval modules; creates `android_batt_wakelocks_merged`, `suspend_slice_` shim, `screen_state_span`, `power_mw_intervals`, `charge_diff_mw`; output has counters, aggregates, and suspend periods.

Dependencies/integration: relies on promoted counters like `ScreenState` and `batt.power_mw`, plus `android_battery_charge` and `android_suspend_state`.

Risks: average-power and charge-difference math assumes valid endpoints and monotonic trace coverage; comments note compatibility shim and legacy naming dependency.

Study notes: dense metric with interval algebra and multiple derived tables; one of the more stateful Android SQL metrics.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_binder.sql`
Purpose: emits an `AndroidBinderMetric` with per-process counts and detailed unaggregated transaction breakdowns.

Important symbols/configuration: includes `android.binder_breakdown`; creates `logical_binder_breakdown`; output nests thread states, blocked functions, and logical reasons under each transaction row from `android_binder_txns`.

Dependencies/integration: depends on several module tables: `android_binder_metrics_by_process`, `android_sync_binder_thread_state_by_txn`, `android_sync_binder_blocked_functions_by_txn`, and breakdown tables.

Risks: large nested repeated subqueries can be expensive; ordering is by `client_dur DESC`, so consumers see a prioritized rather than natural order.

Study notes: canonical example of a rich proto metric assembled from many normalized helper tables.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_metric.sql`
Purpose: scopes critical blocking-call slices to CUJ windows and reports aggregated blocking-call stats per CUJ.

Important symbols/configuration: `RUN_METRIC('android/process_metadata.sql')`; includes slices/binder/blocking-call/render-thread/CUJ modules; creates `blocking_call_slices_scoped_to_cujs` and `android_blocking_calls_cuj_calls`; output nests blocking-call summaries under each CUJ.

Dependencies/integration: hinges on `_android_critical_blocking_calls`, `android_jank_latency_cujs`, `_render_thread_per_process`, and `process_metadata_proto`.

Risks: slice trimming and overlap join duplicate a slice across multiple overlapping CUJs by design; only UI/render thread slices are kept.

Study notes: this metric is about attribution logic more than raw aggregation.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_per_frame_metric.sql`
Purpose: computes blocking-call mean/max count and duration per frame within CUJs.

Important symbols/configuration: imports frame-blocking-call and CUJ modules; `android_blocking_calls_cuj_per_frame_calls` aggregates by CUJ name, call name, and frame; output groups blocking-call per-frame stats under each distinct CUJ/process pair.

Dependencies/integration: uses `_blocking_calls_frame_cuj`, `_android_distinct_frames_in_cuj`, `android_sysui_jank_cujs`, and process metadata.

Risks: aggregation is by `cuj_name` rather than CUJ id, so multiple CUJ instances collapse together intentionally; subquery `GROUP BY b.cuj_name` inside repeated output may hide per-call multiplicity expectations.

Study notes: complements the previous CUJ metric by normalizing against frame count.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_unagg.sql`
Purpose: reports per-process unaggregated blocking-call summaries outside CUJ context.

Important symbols/configuration: builds `process_info`, `android_blocking_calls_unagg_calls`, and `filtered_processes_with_non_zero_blocking_calls`; output nests blocking-call aggregates under process metadata.

Dependencies/integration: depends on `android/process_metadata.sql`, `_android_critical_blocking_calls`, and process tables.

Risks: `filtered_processes_with_non_zero_blocking_calls` is created twice identically, suggesting copy-paste drift; uses plain `CREATE TABLE` instead of `CREATE PERFETTO TABLE` in places, which may reflect older style or intended temp-table semantics.

Study notes: simpler process-centric view of the critical blocking-call dataset.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_boot.sql`
Purpose: large boot metric combining process-state durations, launcher startup, process starts, garbage collection, oom adjuster transitions/durations, and broadcast stats, mostly split by pre/post first user unlock.

Important symbols/configuration: helper functions `get_durations(process_name)` and `first_user_unlocked()`; many views for oom-adjuster transitions and bucket aggregations; output `AndroidBootMetric` has many nested sections.

Dependencies/integration: imports app process starts, broadcasts, garbage collection, oom adjuster, and process metadata modules; also directly reads `slice`, `thread`, `thread_state`, and module tables.

Risks: repeated inline `first_user_unlocked` subqueries create duplication; many aggregates depend on presence of unlock marker slice names and exact process-name strings; metric is broad and therefore schema-sensitive.

Study notes: central Android system-health metric; good place to study how multiple modules are stitched into a single proto.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_boot_unagg.sql`
Purpose: unaggregated boot companion metric with per-process-start rows and post-unlock GC event rows.

Important symbols/configuration: imports process starts, garbage collection, suspend; output nests all apps, broadcast starts, service starts, and GC events with monotonic duration excluding suspend.

Dependencies/integration: depends on `android_app_process_starts`, `android_garbage_collection_events`, `_extract_duration_without_suspend`, and unlock marker slices.

Risks: unlock-timestamp logic is duplicated inline several times; zero/absent unlock marker falls back to `0`, broadening results to the full trace.

Study notes: useful when debugging the aggregate boot metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_broadcasts.sql`
Purpose: emits broadcast count and duration aggregations by intent and process.

Important symbols/configuration: includes `android.broadcasts`; output uses `_android_broadcasts_minsdk_u` for count and duration summaries.

Dependencies/integration: thin wrapper over the imported module.

Risks: field labels contain `brodcast` typos, which likely reflect stable proto field names and should not be casually changed.

Study notes: straightforward aggregate metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_camera.sql`
Purpose: computes camera memory statistics from Pixel-specific camera memory spans.

Important symbols/configuration: includes `pixel.camera`; creates `rss_and_dma_all_camera_span` and weighted-average stats view; outputs `AndroidCameraMetric_Counter`.

Dependencies/integration: relies entirely on `pixel_camera_memory_span`.

Risks: hardware/vendor specificity is explicit; average math uses `dur/1e3` to avoid integer issues per comment.

Study notes: demonstrates weighted averages over span tables.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_camera_unagg.sql`
Purpose: exposes raw per-span camera memory values as an unaggregated metric.

Important symbols/configuration: runs `android/android_camera.sql` first to reuse `rss_and_dma_all_camera_span`; outputs repeated raw value rows.

Dependencies/integration: tightly coupled to the prior metric’s intermediate view.

Risks: if the aggregated metric changes internal view names, this file breaks.

Study notes: good example of metric-on-metric reuse via `RUN_METRIC`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu.sql`
Purpose: assembles a hierarchical CPU usage metric by thread, process, core, and core type from precomputed per-core runtime/frequency stats.

Important symbols/configuration: runs `android_cpu_agg.sql`, `android_cpu_raw_metrics_per_core.sql`, and `process_metadata.sql`; builds `metrics_per_core_type`, `core_proto_per_thread`, `thread_proto_per_process`, process-level core/core-type metrics, and final `AndroidCpuMetric`.

Dependencies/integration: depends on `raw_metrics_per_core`, `thread`, `process`, and `process_metadata`.

Risks: integer math and unit conversions are subtle but documented; requires non-empty process/thread joins for final inclusion.

Study notes: layered composition file; follow the views in order to understand how low-level spans become nested process/thread protos.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_agg.sql`
Purpose: prepares CPU frequency intervals and joins them with `sched` slices per CPU.

Important symbols/configuration: `cpu_freq_view` uses `LEAD` over `cpufreq` counters; `cpu_freq_sched_per_thread` is a `SPAN_LEFT_JOIN` between scheduler slices and frequency spans.

Dependencies/integration: raw input for CPU metrics and reusable by templated raw-per-core computations.

Risks: relies on `cpufreq` naming on `cpu_counter_track`; uses `trace_end()` as fallback end timestamp.

Study notes: foundational preprocessing step for CPU accounting.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_raw_metrics_per_core.sql`
Purpose: templated metric that aggregates runtime and frequency-derived cycle stats per `utid,cpu`.

Important symbols/configuration: requires `{{input_table}}` and `{{output_table}}`; joins `core_type_per_cpu`; computes `millicycles`, `mcycles`, runtime, min/max/avg freq; filters idle threads and `dur != -1`.

Dependencies/integration: run via `RUN_METRIC` from `android_cpu.sql`; requires `android/cpu_info.sql`.

Risks: template substitution is mandatory; arithmetic uses mixed integer/division scaling and assumes `SUM(dur / 1000)` is non-zero.

Study notes: clean example of reusable templated SQL metric code.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_dma_heap.sql`
Purpose: summarizes DMA-BUF heap size evolution and per-process allocation deltas.

Important symbols/configuration: includes `android.memory.dmabuf`; `dma_heap_timeline`, `dma_heap_stats`, `_process_stats`; output reports avg/min/max size, total alloc size, total delta, and per-process deltas.

Dependencies/integration: uses `mem.dma_heap` counters plus `android_dmabuf_allocs`.

Risks: “delta” sums can be negative or netted; average is duration-weighted from counter spans.

Study notes: concise counter-plus-allocation metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_dvfs.sql`
Purpose: computes DVFS residency metrics for any `* Frequency` counter tracks.

Important symbols/configuration: `freq_slice`, `freq_total_duration`, `dvfs_per_band_view`, `dvfs_per_freq_view`; final output is `AndroidDVFSMetric` with repeated frequency residency protos.

Dependencies/integration: scans generic `counter`/`track` tables, not Android-specific helper modules.

Risks: name matching via `GLOB "* Frequency"` is broad and schema/name dependent; duration percentages divide by total duration per track.

Study notes: generic track-based residency analysis.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_fastrpc.sql`
Purpose: reports FastRPC memory usage and allocation totals by subsystem.

Important symbols/configuration: parses subsystem names from counter names using `SUBSTR`/`RTRIM`; builds timeline stats and allocation stats; final output is repeated `AndroidFastrpcMetric_Subsystem`.

Dependencies/integration: uses `mem.fastrpc[...]` and `mem.fastrpc_change...` counters on regular and thread counter tracks.

Risks: string slicing assumes stable counter name formats; only positive allocation deltas contribute to total alloc size.

Study notes: another name-parsing metric derived directly from counters.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_frame_timeline_metric.sql`
Purpose: summarizes frame timeline jank globally and per process, including per-jank-type breakdowns and weighted missed-frame metrics.

Important symbols/configuration: recursive CTE `split_jank_type` tokenizes comma-separated jank types; `android_frame_timeline_metric_per_process`, `per_jank_type_metric`, and `per_process_jank_type_metric` feed final `AndroidFrameTimelineMetric`.

Dependencies/integration: depends on `actual_frame_timeline_slice`, `process`, and `process_metadata`; also expects `dur`, `present_type`, `jank_type`, and `jank_score` semantics from frame timeline data.

Risks: recursive string split assumes delimiter `", "`; dropped-frame durations are nulled out intentionally, affecting percentiles and averages.

Study notes: key metric for frame-timeline-based jank analysis; compare with CUJ metric for a more scoped view.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_stats.sql`
Purpose: emits aggregate garbage collection statistics plus per-process stats.

Important symbols/configuration: runs `process_metadata.sql`, includes `android.garbage_collection`; output pulls from `_android_garbage_collection_stats` and `_android_garbage_collection_process_stats`.

Dependencies/integration: thin serializer over module-generated stats tables.

Risks: assumes module tables have singleton/global row semantics for the top-level select.

Study notes: primarily a packaging layer.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_garbage_collection_unagg.sql`
Purpose: outputs one proto row per GC event with attached process metadata.

Important symbols/configuration: includes GC and suspend modules; computes rates such as `reclaimed_mb/(gc_running_dur/1e6)` and monotonic duration excluding suspend; adds `gc_count = 1`.

Dependencies/integration: depends on `android_garbage_collection_events`, `_extract_duration_without_suspend`, and `process_metadata`.

Risks: divide-by-zero behavior depends on SQLite semantics if durations are zero; left join on metadata means missing process metadata is allowed.

Study notes: event-level counterpart to the aggregated GC stats metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_gpu.sql`
Purpose: computes GPU memory and frequency metrics globally and per process.

Important symbols/configuration: builds `global_gpu_memory_span`; runs templated `process_counter_span_view.sql` and `gpu_counter_span_view.sql`; derives process memory min/max/avg and per-frequency residency metrics, then emits `AndroidGpuMetric`.

Dependencies/integration: uses `GPU Memory` and `gpufreq` counters, `process`, and generated span tables.

Risks: global/process memory aggregation depends on exact track names and `gpu_memory` track type; weighted averages assume valid span durations.

Study notes: combines generic span-generation helpers with direct aggregation.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwcomposer.sql`
Purpose: aggregates HWComposer layer composition, execution-validation stats, and DPU vote counters globally and per display.

Important symbols/configuration: repeatedly runs `composition_layers.sql` for several track names plus `composer_execution.sql`; builds `display_ids`, `metrics_per_display`, `dpu_vote_metrics`; outputs `AndroidHwcomposerMetrics`.

Dependencies/integration: depends on helper metrics’ output tables, process-counter span helpers for DPU votes, and process table joins.

Risks: many track-name string constants encode vendor/platform conventions; DPU vote logic assumes dedicated kernel threads so `pid == tid`.

Study notes: multi-stage orchestration metric with extensive metric reuse via `RUN_METRIC`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_metric.sql`
Purpose: summarizes RenderThread/UI-thread HWUI behavior and memory counters per process.

Important symbols/configuration: views for process selection (`hwui_processes`), slice stats (`hwui_draw_frame`, `hwui_flush_commands`, `hwui_prepare_tree`, `hwui_gpu_completion`, `hwui_ui_record`, shader/cache stats), and process-level memory counters; final output is repeated `ProcessRenderInfo`.

Dependencies/integration: directly uses `sched`, `slice`, `thread`, `process`, thread/process counter tracks.

Risks: matching of UI thread name via `thread.name = substr(process.name, -15)` is heuristic; only processes with a `RenderThread` are considered.

Study notes: older-style direct SQL metric, mostly based on slice-name conventions.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_threads.sql`
Purpose: templated helper defining main/render/GPU-completion/HWC-release thread sets and their relevant slices for an allowlisted process set.

Important symbols/configuration: template variables `{{table_name_prefix}}` and `{{process_allowlist_table}}`; derived views/tables for thread IDs and slices, plus parsed `vsync`/`idx` values from slice names.

Dependencies/integration: reusable helper for other HWUI/jank analyses; depends on `thread`, `process`, `slice`, and `thread_track`.

Risks: heavy reliance on exact thread names and slice naming formats; templated names must stay consistent across callers.

Study notes: this is infrastructure SQL, not a standalone metric output.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_io.sql`
Purpose: aggregates F2FS counter stats and write stats into `AndroidIo`.

Important symbols/configuration: includes `android.io`; output serializes `_android_io_f2fs_counter_stats` and `_android_io_f2fs_aggregate_write_stats`.

Dependencies/integration: wrapper around imported module tables.

Risks: metric content is limited to what the module provides; no local postprocessing.

Study notes: simple aggregation wrapper.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_io_unagg.sql`
Purpose: emits unaggregated F2FS write records.

Important symbols/configuration: includes `android.io`; outputs repeated `AndroidIoUnaggregated_F2fsWriteUnaggreagatedStat` rows from `_android_io_f2fs_write_stats`.

Dependencies/integration: direct module serialization.

Risks: typo in proto type name is likely schema-fixed; should not be “cleaned up” casually.

Study notes: event-level IO metric companion.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_ion.sql`
Purpose: computes ION heap occupancy and allocation totals per heap.

Important symbols/configuration: `ion_timeline`, `ion_heap_stats`, `ion_raw_allocs`, `ion_alloc_stats`; parses heap names from `mem.ion` / `mem.ion_change` counter names; final output is repeated `AndroidIonMetric_Buffer`.

Dependencies/integration: based on counter and thread counter tracks.

Risks: special-cases `mem.ion` and `mem.ion_change` as heap `all`; positive-only allocation delta accounting mirrors allocation rather than net lifetime usage.

Study notes: very similar structure to FastRPC and DMA-heap metrics.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_irq_runtime.sql`
Purpose: reports longest and threshold-exceeding IRQ slice runtimes for hardware and software IRQs.

Important symbols/configuration: filters `slice` on `category = 'irq'`; partitions into `hw_irq_runtime` by `name GLOB 'IRQ (*)'`; top-level metric includes max runtime, count, anomaly ratio, and top 10 longest slices.

Dependencies/integration: uses raw slice table only.

Risks: hardware/software classification is name-based; thresholds are hard-coded to 1 ms and 5 ms.

Study notes: straightforward anomaly-style metric over IRQ slices.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_jank_cuj.sql`
Purpose: emits detailed per-CUJ jank metrics with counter-based, trace-based, and frame-timeline-based summaries plus frame lists.

Important symbols/configuration: runs `android/jank/android_jank_cuj_init.sql`; includes CUJ base/frame-counter modules; output combines CUJ rows, boundaries, layer names, counter metrics, trace metrics, timeline metrics, frame lists, and SF-only frame lists.

Dependencies/integration: depends on many helper tables such as `android_jank_cuj`, `android_jank_cuj_frame`, `android_jank_cuj_frame_timeline`, `android_jank_cuj_counter_metrics`, boundary and layer tables, and `process_metadata_proto`.

Risks: multiple competing metrics views for the same CUJ can diverge; boundary fallback `COALESCE(boundary.ts, cuj.ts)` changes reported CUJ extent semantics.

Study notes: major consumer-facing jank metric; compare with `android_frame_timeline_metric.sql` for broader frame-level aggregation.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk.sql`
Purpose: summarizes LMK events overall and by oom score, plus count of kernel oom-kill instants.

Important symbols/configuration: includes `android.memory.lmk`; `lmk_counts` groups `android_lmk_events` by `oom_score_adj`; output also queries `instant` for `mem.oom_kill`.

Dependencies/integration: relies on LMK events module and on systrace/parser promotion of `mem.oom_kill` instants.

Risks: combines two related but distinct sources (`android_lmk_events` and `instant` table) with potentially different coverage.

Study notes: good downstream evidence that systrace LMK special-casing matters.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk_reason.sql`
Purpose: reconstructs process/ION memory context around each LMK event.

Important symbols/configuration: includes LMK module and runs ION/process memory/process metadata metrics; builds time-point joins `oom_score_at_lmk_time`, `ion_at_lmk_time`, `lmk_process_sizes`, and `lmk_process_sizes_output`; emits repeated LMK entries with nested process lists.

Dependencies/integration: depends on `android_lmk_events`, `oom_score_span`, `ion_timeline`, `rss_and_swap_span`, and `process_metadata`.

Risks: interval joins use `BETWEEN ts AND ts + MAX(dur - 1, 0)` to avoid right-edge inclusivity issues; if spans are missing at LMK timestamps, context fields can disappear.

Study notes: one of the better examples of point-in-time reconstruction from span tables.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_mem.sql`
Purpose: aggregates per-process memory statistics across several counter families and priority buckets into `AndroidMemoryMetric`.

Important symbols/configuration: runs `process_mem.sql`, `span_view_stats.sql`, and `mem_stats_priority_breakdown.sql` for several table names; builds `mem_all_processes`, `mem_all_process_priorities`, `process_priority_view`, and `process_metrics_view`.

Dependencies/integration: relies on generated `*_stats_proto` and `*_by_priority_stats_proto` views from helper SQL scripts.

Risks: wide fan-out of helper-generated view names makes refactors brittle; absence of outer joins in SQLite is worked around via union-derived driving tables.

Study notes: classic orchestration metric assembling several reusable memory-stat helpers.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_mem_unagg.sql`
Purpose: emits unaggregated per-process memory value histories.

Important symbols/configuration: runs `process_mem.sql` plus `process_unagg_mem_view.sql` for anon RSS, swap, file RSS, and anon+swap; builds `process_unagg_metrics_view` and final `AndroidMemoryUnaggregatedMetric`.

Dependencies/integration: depends on helper-generated `*_unagg_values` views and the `process` table.

Risks: only includes processes with non-null names; Java heap is absent here unlike the aggregated memory metric.

Study notes: lower-level complement to `android_mem.sql`.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention.sql`
Purpose: serializes detailed monitor-contention chains, including nested thread-state and blocked-function breakdowns.

Important symbols/configuration: includes `android.monitor_contention`; output iterates `android_monitor_contention_chain` and nests related breakdown tables by `id`.

Dependencies/integration: wholly driven by the imported contention module.

Risks: large nested output size for traces with many contention chains; semantic correctness depends on module-generated chain IDs and joins.

Study notes: detailed forensic metric, not a summary metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_monitor_contention_agg.sql`
Purpose: process-level aggregation of total and main-thread monitor contention counts and durations.

Important symbols/configuration: includes `android.monitor_contention`; computes `full_contention`, `main_thread_contention`, `amc_process_agg`; final output is repeated `ProcessAggregation`.

Dependencies/integration: based on `android_monitor_contention` module table.

Risks: left join means processes with no main-thread contention get nulls unless consumer treats them as zero.

Study notes: summary companion to the detailed contention metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser.sql`
Purpose: wraps templated multiuser event-population logic into a specific “user switch” metric.

Important symbols/configuration: runs `android/android_multiuser_populator.sql` with `output_table_name = event_user_switch`, `start_event = user_start`, `end_event = launcher_end`; final output selects the populated proto row.

Dependencies/integration: thin wrapper over the populator script.

Risks: semantics depend entirely on template parameters and the populator’s event-detection logic.

Study notes: nice example of templated SQL reuse for a concrete metric.

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_multiuser_populator.sql`
Purpose: templated helper that detects multiuser event bounds, computes duration, joins scheduler activity with CPU frequency, derives top CPU consumers, and emits an `AndroidMultiuserMetric_EventData` proto.

Important symbols/configuration: template variables `{{start_event}}`, `{{end_event}}`, `{{output_table_name}}`; `multiuser_events`, `multiuser_timing`, `sp_sched`, `sp_frequency`, `sched_with_frequency`, `cpu_usage_all`, `cpu_usage`; top 25 CPU consumers retained.

Dependencies/integration: includes `android.startup.startups`; uses `slice`, `sched`, `counter`, `cpu_counter_track`, `thread`, and `process`.

Risks: event detection is heuristic and slice-name based; launcher end selection can return multiple startup rows; CPU calculation uses `SUM(dur * freq_khz) / 1e9` as kcycles and depends on span-join fidelity.

Study notes: important helper script for multiuser analyses; illustrates templated event-bound computation plus CPU attribution.
