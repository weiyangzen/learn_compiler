## `sources/perfetto/protos/perfetto/config/profiling/perf_event_config.proto`
Defines the main traced-perf sampling schema: `PerfEventConfig`, nested `CallstackSampling`/`Scope`, and `UnwindMode`. It depends on `common/perf_events.proto` for `PerfEvents.Timebase`, and exposes both modern fields (`timebase`, `followers`, `target_cpu`, `cpuid`) and a large deprecated compatibility surface. Integration-wise this is the ABI between trace configs and perf profiling producers; the biggest risks are version-sensitive semantics (`unwind_state_clear_period_ms`, Android-version-dependent `target_cmdline` matching), expensive unwinding defaults, and keeping deprecated fields out of new configs.

## `sources/perfetto/protos/perfetto/config/profiling/smaps_config.proto`
Small config message for `/proc/pid/smaps` collection with enum `VmaField`, `vma_fields`, and `unaggregated`. No imports; defaults are documented in comments rather than enforced in schema. It likely feeds a smaps-oriented data source, with main risks around default-field assumptions and the `unaggregated` switch causing much larger trace output.

## `sources/perfetto/protos/perfetto/config/protovm/BUILD.gn`
GN wrapper that builds `protovm_config.proto` through `perfetto_proto_library("@TYPE@")`. No deps are declared, so this proto is intentionally standalone. Study note: `@TYPE@` indicates template-driven generation across proto targets; this file is pure build wiring, not logic.

## `sources/perfetto/protos/perfetto/config/protovm/protovm_config.proto`
Minimal config schema with one knob, `ProtoVmConfig.memory_limit_kb`. No imports or nested messages, so it is a narrow ABI surface for a ProtoVM-related data source/component. Risk is mostly semantic drift: all behavior is hidden in consumers because the schema itself carries no validation or units beyond the field name.

## `sources/perfetto/protos/perfetto/config/qnx/BUILD.gn`
Build target for `qnx_config.proto`, with a dependency on `../../common:@TYPE@`. That dependency suggests generated code needs shared common proto types even though the config file itself is simple. Integration role is platform-specific packaging for QNX tracing support.

## `sources/perfetto/protos/perfetto/config/qnx/qnx_config.proto`
QNX-specific tracing config with buffer/cache sizing and event-width controls in `QnxConfig`. It is standalone at the proto level and intended for `trace_qnx_probes`, per the comment. Main risks are operational rather than syntactic: negative/unbounded cache growth via `qnx_cache_max_pages = -1`, and performance/verbosity tradeoffs exposed as raw integers/bools.

## `sources/perfetto/protos/perfetto/config/statsd/BUILD.gn`
Bundles the statsd-facing config protos `atom_ids.proto` and `statsd_tracing_config.proto`. No extra deps are declared because the local import chain stays within the directory. This is the build entry for statsd tracing configuration codegen.

## `sources/perfetto/protos/perfetto/config/statsd/atom_ids.proto`
Huge generated `AtomId` enum mirroring upstream Android statsd atom field IDs. It is intentionally data-heavy and behavior-light, serving as a typed allowlist/selector space for other configs. Main risks are upstream skew and accidental renumbering; study it as generated ABI, not hand-maintained business logic.

## `sources/perfetto/protos/perfetto/config/statsd/statsd_tracing_config.proto`
Defines `StatsdTracingConfig` and `StatsdPullAtomConfig`, importing `atom_ids.proto` to let configs use typed `AtomId` enums with `raw_*` escape hatches. Purpose is selecting push atoms and configuring periodic pull atoms, including package scoping and pull frequency. Key risk is dual representation: callers must avoid duplicate/overlapping enum and raw IDs, and consumers must handle unknown/non-AOSP atoms correctly.

## `sources/perfetto/protos/perfetto/config/stress_test_config.proto`
Schema for stress-test configs, anchored by `StressTestConfig.trace_config` plus shared-memory sizing, producer/thread counts, event limits, nesting depth, and timing distributions. It imports the full `TraceConfig`, so this is effectively a harness config layered on top of real tracing config. Study focus should be the nested `WriterTiming` model and how burst/steady-state timing can stress patching, throughput, and buffer behavior.

## `sources/perfetto/protos/perfetto/config/sys_stats/BUILD.gn`
Build rule for `sys_stats_config.proto`, depending on `../../common:@TYPE@` because the config imports common counter enums. This is standard Perfetto proto packaging for the Linux `/proc` poller data source. No logic beyond target declaration.

## `sources/perfetto/protos/perfetto/config/sys_stats/sys_stats_config.proto`
Defines `SysStatsConfig` for polling `/proc`/`/sys` counters with per-source periods and selected counter enums. It imports `common/sys_stats_counters.proto` for `MeminfoCounters` and `VmstatCounters`, and defines local `StatCounters`. Integration role is scheduling and scoping kernel/system polling; the key risk is that timing constraints are comment-only (`>10ms`, integer multiples), so validation must exist elsewhere.

## `sources/perfetto/protos/perfetto/config/system_info/BUILD.gn`
Single-source proto build for `system_info_config.proto`. No deps means the config is intentionally isolated. This is simple codegen plumbing for a one-shot system-info data source.

## `sources/perfetto/protos/perfetto/config/system_info/system_info_config.proto`
Tiny config for the system-info source, currently exposing only `irq_names`. Comments say the data source is mostly one-off and historically had no options, so this field is an additive extension. Risk is limited; the important study note is that behavior is mostly implicit and driven by producer defaults.

## `sources/perfetto/protos/perfetto/config/test_config.proto`
Fake-producer test schema with `TestConfig` and a broad `DummyFields` submessage covering many scalar wire types. Purpose is exercising producer behavior and protobuf encoding coverage: message count/rate/size, seeded pseudo-random payloads, initial batch behavior, and typed field serialization. Good study target for ABI/wire-format tests because it intentionally spans numeric/string/bytes encodings.

## `sources/perfetto/protos/perfetto/config/trace_config.proto`
Central top-level tracing session schema; it imports common clock/semantic types, `data_source_config.proto`, and `priority_boost_config.proto`. Important symbols are `BufferConfig`, `DataSource`, `BuiltinDataSource`, `TriggerConfig`, `TraceFilter`, `IncidentReportConfig`, `AndroidReportConfig`, semaphores, file-writing controls, and many compatibility/deprecation fields. This is the main control-plane ABI for Perfetto, so risks cluster around backwards compatibility, Android-version-gated semantics, field proliferation, and config interactions such as deferred start, triggers, clone/snapshot behavior, trace filtering, multi-machine routing, and write/flush modes.

## `sources/perfetto/protos/perfetto/config/track_event/BUILD.gn`
GN build wrapper for `track_event_config.proto`. It has no explicit deps and just exposes the generated config API. Study note: this stays separate from the much broader `trace_config.proto` because it configures one specific data source family.

## `sources/perfetto/protos/perfetto/config/track_event/track_event_config.proto`
Defines category/tag filtering and event emission options for track-event SDKs. Key fields are enabled/disabled category/tag globs plus sampling/filtering knobs like `disable_incremental_timestamps`, `timestamp_unit_multiplier`, `filter_debug_annotations`, `enable_thread_time_sampling`, and `filter_dynamic_event_names`. Integration-wise this config gates event selection in producers/SDKs; main risks are subtle precedence rules and differing default semantics between the C++ and C SDKs.

## `sources/perfetto/protos/perfetto/ipc/BUILD.gn`
Builds IPC service definitions from `consumer_port.proto`, `producer_port.proto`, and `relay_port.proto` with both `ipc` and `cpp` generators, and separately builds `wire_protocol.proto` with `zero` and `cpp`. Deps intentionally force `../common:cpp` and `../config:cpp` so generated `.ipc.h` can see generated `.gen.h` types. This file is the bridge between schema and Perfetto’s RPC/codegen toolchain.

## `sources/perfetto/protos/perfetto/ipc/consumer_port.proto`
Defines the consumer-side tracing service RPC surface: session lifecycle, reading buffers, flushes, detach/attach, stats, observability, service-state queries, capabilities, bugreport save, and clone session. It imports common service-state/stats/capability protos plus `trace_config.proto`, making it the main client control protocol. Main risks are streaming semantics (`ReadBuffers`, `ObserveEvents`, `QueryServiceState`), version-gated methods, and complex session-cloning/file-output edge cases that must stay wire-compatible.

## `sources/perfetto/protos/perfetto/ipc/producer_port.proto`
Defines the producer-side RPC contract for connection initialization, data source registration, chunk commits, async commands, trigger activation, synchronization, and descriptor updates. It depends on commit-data, data-source config, and data-source descriptor protos, and its nested async command messages (`SetupTracing`, `SetupDataSource`, `StartDataSource`, `Flush`, `ClearIncrementalState`) model the service-to-producer state machine. Risks are high because this is performance- and ABI-critical: shared-memory negotiation, producer-provided SMBs, async ordering, and backward compatibility with older Android releases all matter.

## `sources/perfetto/protos/perfetto/ipc/relay_port.proto`
Defines a narrow relay-service RPC surface for multi-machine tracing: `InitRelay` and two-phase `SyncClock`. It imports `common/system_info.proto` and carries remote `SystemInfo` plus clock snapshots keyed by builtin clock IDs. Integration role is remote/guest stitching into host traces; the main study point is the phase-based clock sync protocol and its dependence on repeated round trips for accuracy.

## `sources/perfetto/protos/perfetto/ipc/wire_protocol.proto`
Low-level transport frame schema for Perfetto IPC, centered on `IPCFrame` and nested bind/invoke/reply/error/peer-identity messages. It is generator-facing binary tooling rather than end-user config, encoding request IDs, service/method IDs, raw proto payloads, streaming reply state, and special peer identity bootstrapping for relayed connections. Risks are pure protocol compatibility: field numbers and oneof layout are effectively frozen, and comments document security-sensitive behavior around AF_UNIX vs AF_VSOCK/INET identity.

## `sources/perfetto/protos/perfetto/metrics/BUILD.gn`
Builds the top-level metrics proto set with `zero` generation, descriptor emission (`metrics.descriptor`), and visibility scoped to trace-processor metric descriptor generation. It also builds `custom_options.proto` separately with protobuf import dirs. This file is important for understanding how metric schemas become trace-processor descriptors, not just ordinary generated structs.

## `sources/perfetto/protos/perfetto/metrics/android/BUILD.gn`
Large aggregation target for Android metric output protos, all generated with the `zero` generator. It collects many metric schemas under one package for trace-processor outputs. Risk is organizational: this file is the authoritative manifest for Android metric message coverage, so omissions or reordering in code review can silently affect packaging.

## `sources/perfetto/protos/perfetto/metrics/android/ad_services_metric.proto`
Defines simple latency-reporting messages for Ad Services UI, Ad ID, App Set ID, on-device personalization, and an aggregating `AdServicesMetric`. No imports or nested cross-file dependencies. Study note: this is output-schema only; latency semantics and units are encoded by field names/comments, so producer/query logic must stay aligned.

## `sources/perfetto/protos/perfetto/metrics/android/android_anomaly_metric.proto`
Schema for anomaly detection outputs, currently only binder transaction-rate outliers. Important symbols are `Unit`, `ProcessAnomaly`, and nested `Binder` groups for max incoming/outgoing per-second counts. It is narrow but extensible; risk is that consumers may assume binder-only coverage even though comments explicitly position this as a future multi-anomaly container.

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_call.proto`
Defines the reusable `AndroidBlockingCall` record with count and duration aggregates in both ms and ns. No imports, so it acts as a common leaf schema reused by multiple blocking-call metrics. The duplicated unit fields are the main consistency risk.

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_call_per_frame.proto`
Per-frame analogue of `AndroidBlockingCall`, focused on max/mean duration and count per frame. Standalone schema, intended as a shared submessage for frame-oriented CUJ outputs. Same study caveat applies: duplicated ms/ns values require producers to keep conversions consistent.

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_metric.proto`
Aggregated blocking-call metric per Android CUJ, importing `android_blocking_call.proto` and `process_metadata.proto`. Key structure is repeated `Cuj` entries holding identity, timing, process metadata, and repeated `blocking_calls`. Integration role is trace-processor output for jank/CUJ analysis; risk is correlating CUJ IDs/names correctly across traces and keeping per-CUJ timestamps in ns.

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_per_frame_metric.proto`
Similar to the prior file, but aggregates blocking-call behavior per frame within jank CUJs using `AndroidBlockingCallPerFrame`. Dependencies are `android_blocking_call_per_frame.proto` and `process_metadata.proto`. Study note: aggregation is by CUJ name rather than per-instance ID, which can affect downstream interpretation.

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_unagg.proto`
Unaggregated blocking-call output keyed by process metadata and repeated `AndroidBlockingCall` records. It imports the shared blocking-call and process metadata schemas. This is a broader trace summary than the CUJ-focused variants; risk is output size and ambiguity when multiple process instances share names.

## `sources/perfetto/protos/perfetto/metrics/android/android_boot.proto`
Large boot-analysis output schema mixing high-level durations, launcher startup, process start aggregation, GC aggregation, oom-adjuster transitions, and broadcast summaries. It has no imports, so it is self-contained despite being semantically dense. Main risks are breadth and duplicated concepts: many nested aggregates encode similarly shaped statistics, so query and consumer naming discipline matters.

## `sources/perfetto/protos/perfetto/metrics/android/android_boot_unagg.proto`
Small container for post-boot unaggregated outputs, importing `app_process_starts_metric.proto` and `android_garbage_collection_unagg_metric.proto`. It ties together two lower-level metrics rather than defining new scalar fields. Integration role is a convenience envelope for boot investigations.

## `sources/perfetto/protos/perfetto/metrics/android/android_broadcasts_metric.proto`
Aggregated broadcast metric with count and duration breakdowns by intent and process. Standalone schema; essentially a trimmed, broadcast-only subset of similar structures seen in `android_boot.proto`. Risk is naming/typo stability (`brodcast_*` fields are misspelled but fixed ABI once published).

## `sources/perfetto/protos/perfetto/metrics/android/android_frame_timeline_metric.proto`
Frame timeline summary schema importing `process_metadata.proto`, with global and per-process frame/jank statistics and nested `JankTypeMetric`. Important fields cover missed frames, weighted missed frames, duration percentiles, dropped frames, and breakdown by present type. This is a core Android UI performance output; risks are semantic overlap with CUJ metrics and maintaining consistency across weighted/unweighted counters.

## `sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_stats.proto`
Detailed aggregated GC efficiency and heap-usage schema, including global window stats and repeated per-process `ProcessStats`, with `process_metadata.proto` imported. It captures heap size/allocation/utilization, GC running time, and startup interference/efficiency metrics. Main study point is that many fields are derived ratios over a time window, so downstream readers must treat them as analysis outputs, not raw counters.

## `sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_unagg_metric.proto`
Per-GC-event output schema with timing, reclaimed memory, heap bounds, scheduling-state durations, identity fields, and optional `AndroidProcessMetadata`. This is the event-level companion to aggregated GC stats. Risks are schema verbosity and typoed comments/field descriptions, but the more important technical note is that it exposes both wall and CPU/runtime views for each GC.

## `sources/perfetto/protos/perfetto/metrics/android/android_oom_adjuster_metric.proto`
Encodes OOM-adjuster transition counts and bucket-duration aggregates in three grouping modes plus duration stats by reason. It is self-contained and structurally parallels the OOM-adjuster portions embedded in `android_boot.proto`. Main risk is duplicated schema concepts across files, which can drift if one evolves and the other does not.

## `sources/perfetto/protos/perfetto/metrics/android/android_sysui_notifications_blocking_calls_metric.proto`
Very small wrapper around repeated `AndroidBlockingCall` for SystemUI notifications. It imports the shared blocking-call schema and adds no extra metadata. Integration role is narrow and explicit: consumer code must know the scope from the message type, because the payload itself does not restate it.

## `sources/perfetto/protos/perfetto/metrics/android/anr_metric.proto`
Defines `AndroidAnrMetric` as repeated `Anr` records with error ID, process identity, subject, and timestamp. No imports; simple event summary output. Risk is low, but study note: field comments signal extensibility (`Next id: 12`) so additions are expected.

## `sources/perfetto/protos/perfetto/metrics/android/app_process_starts_metric.proto`
Process-start summary for apps started after boot-complete, with repeated `ProcessStart` lists for all apps, broadcast-started apps, and service-started apps. No imports. It is an output-only boot-analysis helper; main risk is interpreting `proc_start_dur`, `bind_app_dur`, `intent_dur`, and `total_dur` as overlapping rather than strictly additive unless query logic guarantees that relationship.

## `sources/perfetto/protos/perfetto/metrics/android/auto_metric.proto`
Android Auto multiuser metric with repeated `EventData` for user switches and nested `UserData` capturing prior-user resource usage. Standalone schema. Integration role is specialized automotive UX/perf analysis; main study note is that event boundaries are represented by string labels (`start_event`, `end_event`) rather than enums.

## `sources/perfetto/protos/perfetto/metrics/android/batt_metric.proto`
Battery metric schema with time-series `BatteryCounters`, summary `BatteryAggregates`, and repeated suspend periods. No imports. It combines raw-ish telemetry and derived aggregates; risks are unit handling and dependence on specific trace sources like `power/suspend_resume` for some fields.

## `sources/perfetto/protos/perfetto/metrics/android/binder_metric.proto`
Rich binder analysis output with per-process counts and unaggregated transaction breakdowns including client/server identity, durations, OOM/package metadata, thread-state breakdowns, blocked functions, and logical reasons. No imports, so all structure is local. This is one of the denser metrics ABIs; risks are schema complexity, reserved-field history, and keeping client/server timing semantics clear.

## `sources/perfetto/protos/perfetto/metrics/android/camera_metric.proto`
Small aggregated camera memory-pressure metric exposing min/max/avg of combined GCA/cameraserver/HAL RSS plus DMA. Standalone schema. Study note: comments explicitly document simplifying assumptions and “latest process wins” behavior, which are critical for interpreting the output.

## `sources/perfetto/protos/perfetto/metrics/android/camera_unagg_metric.proto`
Unaggregated time-series version of camera memory pressure with per-sample component values and a combined `value`. No imports. Integration role is debugging the aggregated camera metric; main risk is higher output volume and the same simplifying assumptions called out in comments.

## `sources/perfetto/protos/perfetto/metrics/android/codec_metrics.proto`
Large codec-framework metric importing `cpu_metric.proto` for `AndroidCpuMetric.CoreTypeData`. Important structures are `Detail`, `CodecFunction`, `CpuUsage`, rail-level `Energy`, and `Rail.Info`, covering CPU, latency, and energy views. Risks are complexity and mixed scopes (thread/process/function/rail/session) inside one envelope, so consumers need careful normalization.

## `sources/perfetto/protos/perfetto/metrics/android/cpu_metric.proto`
Core Android CPU usage output schema importing `process_metadata.proto`, with reusable `Metrics` and hierarchical `CoreData`, `CoreTypeData`, `Thread`, and `Process` breakdowns. It models runtime, cycles, and frequency summaries at process/thread/core/core-type granularity. Integration role is foundational: many higher-level metrics can reuse or align with these breakdowns, so field-number stability and unit clarity matter.

## `sources/perfetto/protos/perfetto/metrics/android/display_metrics.proto`
Display subsystem metric with duplicate-frame counts, refresh-rate stats, update-power-state runtime, and DPU/DDIC underrun breakdowns. No imports. Main risks are schema evolution and deprecation handling (`total_dpu_underrun_count` deprecated in favor of nested `DpuState`), plus multiple similar concepts split between global and per-display views.

## `sources/perfetto/protos/perfetto/metrics/android/dma_heap_metric.proto`
Aggregated dma-buf heap metric with global size stats and repeated per-process delta ownership. Standalone output schema. Study note: `delta_bytes` semantics are trace-window deltas, not instantaneous usage, so consumers should not read them as current heap size.

## `sources/perfetto/protos/perfetto/metrics/android/dvfs_metric.proto`
Simple frequency-residency metric for DVFS, centered on `FrequencyResidency` and repeated `BandStat`. No imports. Integration role is summarized residency from clock-rate traces; main risk is that percentages and durations are derived metrics whose denominator is implicit.

## `sources/perfetto/protos/perfetto/metrics/android/fastrpc_metric.proto`
fastrpc memory summary with repeated subsystem-level size aggregates and total allocation size. Standalone. It is analogous to other memory metrics but scoped to DSP/remoteproc-style subsystems, with low schema complexity.

## `sources/perfetto/protos/perfetto/metrics/android/g2d_metric.proto`
G2D hardware/software frame-processing metric with per-instance and rolled-up counts/duration summaries, plus reserved old ns fields. No imports. Main study point is the split between `g2d_hw` and `g2d_sw` plus ABI-preserving use of `reserved` after field-type changes.

## `sources/perfetto/protos/perfetto/metrics/android/gpu_metric.proto`
GPU memory and frequency metric with per-process memory stats and repeated per-GPU `FrequencyMetric` residency summaries. Standalone schema. Risks are multi-GPU interpretation and unit consistency across int64 memory/frequency fields and double duration/percentage fields.

## `sources/perfetto/protos/perfetto/metrics/android/hwcomposer.proto`
Large HWC metric covering layer composition counts, validation-path counts, execution times, DPU vote metrics, and per-display replicas of most totals. No imports. Integration-wise this is display-pipeline performance output; risks are breadth, duplicated global/per-display fields, and interpretation of non-weighted vs weighted averages from comments.

## `sources/perfetto/protos/perfetto/metrics/android/hwui_metric.proto`
Per-process HWUI/RenderThread performance and memory metric via repeated `ProcessRenderInfo`. It captures CPU time, frame draw/flush/tree prep/GPU completion/UI record timings, shader cache behavior, and multiple memory categories. This is a dense UI rendering summary; the main risk is that all fields are per-process aggregates without explicit trace-window metadata.

## `sources/perfetto/protos/perfetto/metrics/android/io_metric.proto`
Aggregated Android I/O metric focused on F2FS counters and write statistics. No imports, with nested `F2fsCounterStats` and `F2fsWriteStats`. Study note: field names imply aggregation dimensions but do not encode filesystem/device identifiers, so scope is global over the analyzed trace selection.

## `sources/perfetto/protos/perfetto/metrics/android/io_unagg_metric.proto`
Unaggregated F2FS write attribution by thread/process/inode/device. Standalone schema and explicitly documented as potentially large output. Main risk is output explosion; the narrow field set shows this is for drill-down attribution rather than general dashboards.

## `sources/perfetto/protos/perfetto/metrics/android/ion_metric.proto`
Older Android ION memory summary with repeated `Buffer` aggregates and total allocation size. No imports. It parallels dma-heap/fastrpc memory metrics, so study it as part of a family of memory-output schemas with similar conventions.

## `sources/perfetto/protos/perfetto/metrics/android/irq_runtime_metric.proto`
IRQ runtime metric with top-slice details, over-threshold stats, and separate `hw_irq`/`sw_irq` summaries. Standalone schema. Important study point is that threshold values are stored as strings, suggesting thresholds may be human-readable labels rather than pure numeric cutoffs.

## `sources/perfetto/protos/perfetto/metrics/android/jank_cuj_metric.proto`
High-detail CUJ jank metric importing `process_metadata.proto`, with repeated CUJs, nested per-frame records, and three different metric derivations (`counter_metrics`, `timeline_metrics`, `trace_metrics`). It is a major Android UX-performance ABI and combines identity, timing, missed-frame counts, duration percentiles, callback-miss counts, and optional `layer_name`. Risks are semantic overlap between the three metric sources and correctly interpreting app-vs-SF misses and weighted scores.

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_class_stats.proto`
Per-process heap class statistics with sample timestamps and repeated `TypeCount` entries including reachable/dominated/native sizes and counts, importing `process_metadata.proto`. Compared with `java_heap_histogram.proto`, this is more detailed and uses 64-bit sizes/counts. Main risk is output volume and complex ownership semantics (`reachable` vs `dominated`) that consumers must understand.

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_histogram.proto`
Histogram-style Java heap stats by type/category, with per-sample repeated `TypeCount` and per-process `InstanceStats`, importing `process_metadata.proto`. It is a lighter-weight class breakdown than `java_heap_class_stats.proto`, using smaller integer types and fewer dimensions. Study note: category bucketing is explicit here, which likely makes this more dashboard-friendly than the class-stats variant.

## `sources/perfetto/protos/perfetto/metrics/android/java_heap_stats.proto`
General per-process heap dump summary importing `process_metadata.proto`, with samples containing heap size, reachable size, RSS/swap, dma-buf RSS, OOM score, and uptime. This is the coarse-grained companion to the class/histogram heap outputs. Risks are reserved/deprecated history and mixed notions of “heap” versus resident-memory counters in one sample.

## `sources/perfetto/protos/perfetto/metrics/android/lmk_metric.proto`
Compact LMK summary with total kill count, counts by `oom_score_adj`, and `oom_victim_count` for OOM reaper kills. No imports. It is simple and stable, intended for high-level memory-pressure summaries rather than root-cause attribution.

## `sources/perfetto/protos/perfetto/metrics/android/lmk_reason_metric.proto`
LMK root-cause/context metric importing `process_metadata.proto`, with repeated `Lmk` snapshots that include ion heap size and a list of process memory states present at kill time. This complements `lmk_metric.proto` by preserving surrounding state. Main risk is output size and the fact that “reason” is inferred from contextual process inventory rather than an explicit cause enum.

## `sources/perfetto/protos/perfetto/metrics/android/mem_metric.proto`
Aggregated Android memory metric with process-name grouping, total counters, and per-priority breakdowns. Important reusable structures are `ProcessMemoryCounters` and scalar `Counter` with min/max/avg/delta, including optional Java heap where ART events exist. Study note: grouping by process name can merge multiple instances, so comments explicitly define tie-breaking behavior for `delta`.

## `sources/perfetto/protos/perfetto/metrics/android/mem_unagg_metric.proto`
Unaggregated per-process memory time series, with repeated values for anon/file RSS, swap, and combined anon+swap. No imports. It is the detailed counterpart to `mem_metric.proto`; main risk is interpreting per-sample `oom_score` and `value` without explicit sampling-source metadata in the schema.
