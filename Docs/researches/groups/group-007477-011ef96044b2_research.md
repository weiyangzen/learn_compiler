## `sources/perfetto/protos/perfetto/trace/power/BUILD.gn`
Purpose: declares the `perfetto/trace/power` proto library via `perfetto_proto_library("@TYPE@")`. Important config: depends on `../../common:@TYPE@` and compiles four power-related schemas. Integration role: build glue that makes these messages available to trace producers/readers. Risk/study note: changes here affect codegen visibility and transitive descriptor contents, not runtime behavior directly.

## `sources/perfetto/protos/perfetto/trace/power/android_energy_estimation_breakdown.proto`
Purpose: models Android ODPM energy-consumer results in trace form. Important symbols: `AndroidEnergyEstimationBreakdown`, nested `EnergyUidBreakdown`, `energy_consumer_descriptor`, `energy_consumer_id`, total `energy_uws`, and per-UID attribution. Dependencies: imports `AndroidEnergyConsumerDescriptor` from common protos. Integration role: emitted as `TracePacket.android_energy_estimation_breakdown`. Risks/study: descriptor must appear early in a session; consumers need to reconcile `energy_consumer_id` with descriptor IDs and tolerate partial per-UID attribution.

## `sources/perfetto/protos/perfetto/trace/power/android_entity_state_residency.proto`
Purpose: records device power-entity states and residency counters from PowerStats HAL style data. Important symbols: `EntityStateResidency`, `PowerEntityState` metadata table, and repeated `StateResidency` samples keyed by `entity_index`/`state_index`. Integration role: `TracePacket.entity_state_residency`. Risks/study: the schema assumes index-based joins between descriptor-like state metadata and later samples; trace readers must handle the “metadata only at trace start” pattern.

## `sources/perfetto/protos/perfetto/trace/power/battery_counters.proto`
Purpose: captures instantaneous and cumulative battery measurements. Important symbols: `charge_counter_uah`, `capacity_percent`, signed `current_ua`, `current_avg_ua`, optional `name`, `energy_counter_uwh`, `voltage_uv`. Integration role: `TracePacket.battery`. Risks/study: mixed units and sign conventions matter; `name` is only relevant for multi-battery devices.

## `sources/perfetto/protos/perfetto/trace/power/power_rails.proto`
Purpose: represents rail descriptors and sampled energy counters for hardware power rails. Important symbols: `RailDescriptor`, `EnergyData`, and `session_uuid` for correlating descriptor/index spaces. Integration role: `TracePacket.power_rails`. Risks/study: descriptor packets are session-scoped and expected near trace start; readers must key rail indices by `session_uuid`, not globally.

## `sources/perfetto/protos/perfetto/trace/profiling/BUILD.gn`
Purpose: declares the profiling proto library. Important config: imports `proto_library.gni`, depends on `../../common:@TYPE@`, and includes ART, heap, profile, deobfuscation, and smaps schemas. Integration role: central build aggregation for profiling packet types referenced by `TracePacket`. Risk/study note: source list determines what lands in generated bindings and descriptors.

## `sources/perfetto/protos/perfetto/trace/profiling/art_process_metadata.proto`
Purpose: stores Java/ART process metadata, especially OOM-triggered heap-dump context. Important symbols: `JavaFrame`, `JavaStack`, `ArtProcessMetadata` with `pid`, `uid`, process/package names, and OOM size/free-memory fields plus `oom_thread_java_stack`. Integration role: `TracePacket.art_process_metadata`. Risks/study: this is point-in-time metadata, not a streaming profile; consumers should not assume all heap dumps have OOM fields populated.

## `sources/perfetto/protos/perfetto/trace/profiling/deobfuscation.proto`
Purpose: carries R8/ProGuard-like deobfuscation mappings. Important symbols: `ObfuscatedMember`, `ObfuscatedClass`, `DeobfuscationMapping`; method members include obfuscated/source line ranges for inline-chain disambiguation. Integration role: imported by heap/profile schemas and emitted as `TracePacket.deobfuscation_mapping`. Risks/study: line-range semantics are crucial for correct inline method recovery; field/method name qualification rules are intentionally nuanced.

## `sources/perfetto/protos/perfetto/trace/profiling/heap_graph.proto`
Purpose: encodes managed heap object graphs for Android Runtime. Important symbols: `HeapGraphRoot`, `HeapGraphType`, `HeapGraphObject`, top-level `HeapGraph` with incremental dump support (`continued`, `index`) and intern-like `field_names`/`location_names`. Dependencies: public-imports `deobfuscation.proto` and imports `profile_common.proto` for `InternedString`. Integration role: `TracePacket.heap_graph`. Risks/study: space-saving encodings (`id_delta`, `reference_field_id_base`, packed IDs) require careful decoder logic; liveness is derived from roots, not explicit flags.

## `sources/perfetto/protos/perfetto/trace/profiling/profile_common.proto`
Purpose: defines shared interning and symbolization types for profiling data. Important symbols: `InternedString`, `Line`, `AddressSymbols`, `ModuleSymbols`, `Mapping`, `Frame`, `Callstack`. Integration role: reused by `ProfilePacket`, `HeapGraph`, and `TrackEvent` inline-vs-interned callstack concepts. Risks/study: several fields are IID-based with strict “0 means unset” semantics; `Frame.mapping_id` requires `rel_pc` when set.

## `sources/perfetto/protos/perfetto/trace/profiling/profile_packet.proto`
Purpose: main schema for heap profiling, streaming allocation/free, streaming stack sampling, and perf-event sampling. Important symbols: `ProfilePacket` with `HeapSample`, `ProcessHeapSamples`, `ProcessStats`, `continued/index`; `StreamingAllocation`, `StreamingFree`, `StreamingProfilePacket`, `PerfSample`, `PerfSampleDefaults`, and profiling enums in `Profiling`. Dependencies: imports `perf_events.proto` and `profile_common.proto`. Integration role: multiple `TracePacket` fields (`profile_packet`, `streaming_allocation`, `streaming_free`, `streaming_profile_packet`, `perf_sample`). Risks/study: this file mixes several distinct producer protocols; sequence continuity, interning fallbacks, and “status packet vs real sample” variants are easy places to misread.

## `sources/perfetto/protos/perfetto/trace/profiling/smaps.proto`
Purpose: records process memory maps either entry-by-entry or in packed structure-of-arrays form. Important symbols: `SmapsEntry`, `PackedSmaps`, `SmapsPacket`. Integration role: `TracePacket.smaps_packet`. Risks/study: `PackedSmaps` requires all repeated packed arrays to have identical logical lengths; `name_id` vs `aggregate_count` semantics depend on collection mode.

## `sources/perfetto/protos/perfetto/trace/ps/BUILD.gn`
Purpose: declares the process-stats/tree proto library. Important config: no explicit deps, sources are `process_stats.proto` and `process_tree.proto`. Integration role: exposes periodic process metrics and inventory snapshots to `TracePacket`. Risk/study note: minimal build file; most semantics live in the proto comments.

## `sources/perfetto/protos/perfetto/trace/ps/process_stats.proto`
Purpose: periodic sampled per-process and per-thread stats, separate from structural process metadata. Important symbols: `ProcessStats.Process`, `Thread`, `FDInfo`, memory counters, `oom_score_adj`, Chrome footprint fields, smaps-rollup fields, runtime user/kernel counters, and `collection_end_timestamp`. Integration role: `TracePacket.process_stats`. Risks/study: samples are sparse/delta-like at field level because unchanged counters may be omitted; trace processor comments indicate downstream counter-size coupling.

## `sources/perfetto/protos/perfetto/trace/ps/process_tree.proto`
Purpose: system-derived process/thread inventory metadata. Important symbols: `ProcessTree.Process`, `Thread`, `cmdline_is_comm`, namespace IDs (`nspid`, `nstid`), creation time, `is_kthread`, and `collection_end_timestamp`. Integration role: `TracePacket.process_tree`, distinct from newer `TrackDescriptor`-based descriptors. Risks/study: messages are incremental and non-exhaustive by design, so consumers must merge across packets and tolerate missing threads.

## `sources/perfetto/protos/perfetto/trace/remote_clock_sync.proto`
Purpose: records clock-alignment measurements between machines. Important symbols: `RemoteClockSync`, nested `SyncedClocks` with paired `ClockSnapshot` values for client and host. Dependency: imports `clock_snapshot.proto`. Integration role: `TracePacket.remote_clock_sync`. Risks/study: comments imply a multi-packet round-trip protocol; consumers should understand these are synchronization observations, not ordinary event timestamps.

## `sources/perfetto/protos/perfetto/trace/statsd/BUILD.gn`
Purpose: declares the statsd trace proto library. Important config: depends on `../../common:@TYPE@` and only builds `statsd_atom.proto`. Integration role: makes statsd atom packets available as a trace field. Risk/study note: build is simple, but schema compatibility with external statsd data is the critical contract.

## `sources/perfetto/protos/perfetto/trace/statsd/statsd_atom.proto`
Purpose: wraps one or more Android statsd atoms for efficient trace injection. Important symbols: empty placeholder `Atom` and `StatsdAtom` with repeated `atom` and `timestamp_nanos` arrays of matching cardinality. Integration role: `TracePacket.statsd_atom`. Risks/study: the message intentionally avoids importing Android’s massive `atoms.proto`; correctness depends on out-of-band compatibility with `shell_data.proto` and external atom encoding.

## `sources/perfetto/protos/perfetto/trace/sys_stats/BUILD.gn`
Purpose: declares the sys-stats proto library. Important config: depends on `../../common:@TYPE@`, source is `sys_stats.proto`. Integration role: packages Linux system-stat counters for trace usage. Risk/study note: a single schema covers many optional counter families.

## `sources/perfetto/protos/perfetto/trace/sys_stats/sys_stats.proto`
Purpose: large umbrella schema for Linux system counters from `/proc` and `/sys`. Important symbols: `MeminfoValue`, `VmstatValue`, `CpuTimes`, IRQ/softirq counts, `DevfreqValue`, `BuddyInfo`, `DiskStat`, `PsiSample`, `ThermalZone`, `CpuIdleState`, `SlabInfo`, and `collection_end_timestamp`. Dependency: imports `sys_stats_counters.proto` enums. Integration role: `TracePacket.sys_stats`. Risks/study: units vary by field family, many counters are config-gated, and some lists are per-resource tables rather than time-series scalars.

## `sources/perfetto/protos/perfetto/trace/system_info/BUILD.gn`
Purpose: declares system-info protos for hardware inventory. Important config: sources are `cpu_info.proto`, `gpu_info.proto`, `interrupt_info.proto`; no explicit deps. Integration role: build target for device-info packets. Risk/study note: unlike stats, these are mostly descriptor-style metadata.

## `sources/perfetto/protos/perfetto/trace/system_info/cpu_info.proto`
Purpose: captures CPU topology/identity metadata from procfs/sysfs. Important symbols: `CpuInfo`, `Cpu`, `ArmCpuIdentifier`, per-CPU available frequencies, `capacity`, and `features` bitmap. Integration role: `TracePacket.cpu_info`. Risks/study: `features` is only meaningful relative to an external allowlist header referenced in comments.

## `sources/perfetto/protos/perfetto/trace/system_info/gpu_info.proto`
Purpose: describes GPUs present on the device. Important symbols: `GpuInfo.Gpu`, user-facing `name`, `vendor`, `model`, `architecture`, binary `uuid`, `pci_bdf`, and repeated vendor `extra_info` key/value pairs. Integration role: `TracePacket.gpu_info`; list index is the `gpu_id` join key elsewhere. Risks/study: UI naming expectations are explicitly encoded in comments; producers should disambiguate duplicate names themselves.

## `sources/perfetto/protos/perfetto/trace/system_info/interrupt_info.proto`
Purpose: captures IRQ ID-to-name mappings at trace start. Important symbols: `InterruptInfo`, nested `InterruptMapping` with `irq_id` and human-readable `name`. Integration role: `TracePacket.interrupt_info`, emitted by `linux.system_info` when configured. Risks/study: mapping is hardware-IRQ only and start-of-trace scoped; later IRQ renames or dynamic identities are not represented.

## `sources/perfetto/protos/perfetto/trace/test_event.proto`
Purpose: dedicated testing-only trace payload. Important symbols: top-level `TestEvent`, nested recursive `TestPayload`, ProtoVM test messages (`ProtoVmMessage`, `ProtoVmPatch`, `ProtoVmIncrementalState`), and imported `DebugAnnotation` use. Integration role: wired into `TracePacket.for_testing`. Risks/study: this file intentionally exercises nested payloads, incremental merge semantics, and ProtoVM state handling rather than production behavior.

## `sources/perfetto/protos/perfetto/trace/test_extensions.proto`
Purpose: defines TrackEvent extensions used by integration tests. Important symbols: `extend TrackEvent` block allocating IDs `9900`-`9905` and nested `TestExtensionChild`. Dependencies: public-imports `track_event.proto` and imports `debug_annotation.proto`. Integration role: used by descriptor-based extension tests and `diff_test_trace_processor.py`. Risks/study: extension IDs sit inside the reserved test range documented elsewhere; this is descriptor/compatibility scaffolding, not product schema.

## `sources/perfetto/protos/perfetto/trace/trace.proto`
Purpose: minimal wrapper for a file-stored Perfetto trace. Important symbol: repeated `TracePacket packet = 1`. Dependency: imports `trace_packet.proto`. Integration role: convenience container for file persistence, while streaming systems may emit raw `TracePacket`s directly. Risks/study: comments explicitly forbid adding fields, preserving this as a pure wrapper.

## `sources/perfetto/protos/perfetto/trace/trace_packet.proto`
Purpose: the core schema of Perfetto traces, defining packet timestamping, sequencing, incremental-state rules, and the huge union of payload types. Important symbols: `TracePacket`, nested `ProtoVms`, `timestamp`, `timestamp_clock_id`, `oneof data`, trusted metadata fields, `interned_data`, `SequenceFlags`, `trace_packet_defaults`, `previous_packet_dropped`, `first_packet_on_sequence`, `machine_id`. Dependencies: imports nearly every trace-domain schema shown here and many others. Integration role: every trace producer/consumer centers on this message. Risks/study: this is the highest-coupling ABI surface; field numbers, sequence semantics, incremental-state resets, and stable-vs-unstable API comments matter more than any single payload field.

## `sources/perfetto/protos/perfetto/trace/trace_packet_defaults.proto`
Purpose: defines per-sequence default values mirroring selected `TracePacket` fields. Important symbols: `TracePacketDefaults`, default `timestamp_clock_id`, `TrackEventDefaults`, `PerfSampleDefaults`, `V8CodeDefaults`. Dependencies: imports `v8.proto`, `profile_packet.proto`, `track_event.proto`. Integration role: consumed together with `TracePacket.sequence_flags`/incremental-state handling. Risks/study: field IDs intentionally match `TracePacket`; readers must apply these defaults sequence-locally, not globally.

## `sources/perfetto/protos/perfetto/trace/trace_uuid.proto`
Purpose: standalone trace UUID packet. Important symbols: `TraceUuid.msb` and `lsb`. Integration role: `TracePacket.trace_uuid`, decoupling persisted-trace identity from session config identity. Risks/study: comments note snapshot use-cases where trace UUID diverges from `TraceConfig` UUID fields.

## `sources/perfetto/protos/perfetto/trace/track_event/BUILD.gn`
Purpose: declares the TrackEvent schema set and emits a descriptor artifact. Important config: many source protos, `generate_descriptor = "track_event.descriptor"`, `descriptor_root_source = "track_event.proto"`, and restricted `generator_visibility` for trace-processor codegen. Integration role: build-time foundation for the stable TrackEvent API and dynamic extension reflection. Risks/study: descriptor generation is part of downstream import/testing pipelines, not just language bindings.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_active_processes.proto`
Purpose: tiny Chrome-specific typed TrackEvent payload listing connected PIDs. Important symbol: `ChromeActiveProcesses.pid`. Integration role: imported by `track_event.proto` as an optional typed argument. Risks/study: semantics are service-connection state, not OS process inventory.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_application_state_info.proto`
Purpose: typed TrackEvent payload for Chrome Android application state transitions. Important symbols: `ChromeApplicationStateInfo` and enum `ChromeApplicationState`. Integration role: optional `TrackEvent.chrome_application_state_info`. Risks/study: enum values are copied from Chromium headers, so consumers should treat numeric compatibility as external-source driven.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_compositor_scheduler_state.proto`
Purpose: rich typed payload mirroring Chrome compositor scheduler JSON state traces. Important symbols: top-level enum `ChromeCompositorSchedulerAction`, `ChromeCompositorSchedulerState`, `ChromeCompositorStateMachine` with `MajorState`/`MinorState`, `BeginFrameArgs`, `BeginImplFrameArgs`, observer/source state, and timing history. Dependency: imports `source_location.proto`. Integration role: optional `TrackEvent.cc_scheduler_state`. Risks/study: very detailed and Chrome-specific; many timestamps are absolute or delta microseconds with comments documenting semantics, so misuse is easy.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_content_settings_event_info.proto`
Purpose: carries Chrome content-settings event details. Important symbol: `number_of_exceptions`. Integration role: optional `TrackEvent.chrome_content_settings_event_info`. Risks/study: narrow schema, effectively one UMA-like count.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_frame_reporter.proto`
Purpose: deprecated Chrome frame-presentation/drop diagnostic payload kept for compatibility. Important symbols: `ChromeFrameReporter`, enums `State`, `FrameDropReason`, `ScrollState`, `FrameType`, and multiple booleans describing animations/checkerboarding/latency. Integration role: imported by `track_event.proto` as deprecated `chrome_frame_reporter`. Risks/study: comments explicitly point producers/consumers to a newer Chromium-side schema; treat this as legacy decode support.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_histogram_sample.proto`
Purpose: models individual Chrome UMA histogram samples. Important symbols: internable `HistogramName`, `ChromeHistogramSample` with `name_hash`, inline `name`, sample value, and `name_iid`. Integration role: optional `TrackEvent.chrome_histogram_sample`. Risks/study: only one of `name` or `name_iid` should be used; name hash translation may rely on separate translation tables.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_keyed_service.proto`
Purpose: identifies a Chrome keyed service related to an event. Important symbol: `ChromeKeyedService.name`. Integration role: optional `TrackEvent.chrome_keyed_service`. Risks/study: free-form static service names are convenient but not schema-stable identifiers.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_latency_info.proto`
Purpose: typed payload for Chrome input-latency pipeline tracking. Important symbols: `ChromeLatencyInfo.trace_id`, ordered-but-not-tag-ordered `Step` enum, `LatencyComponentType`, repeated `ComponentInfo`, input/coalescing metadata. Integration role: optional `TrackEvent.chrome_latency_info`. Risks/study: comments warn that semantic order is enum declaration order, not field/tag order; multiple ID concepts (`trace_id`, `gesture_scroll_id`, `touch_id`) coexist.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_legacy_ipc.proto`
Purpose: identifies legacy Chromium IPC messages for send-side events. Important symbols: `ChromeLegacyIpc.MessageClass`, `message_class`, `message_line`. Integration role: optional `TrackEvent.chrome_legacy_ipc`. Risks/study: this is legacy IPC taxonomy, not Mojo; numeric classes mirror Chromium definitions externally.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_message_pump.proto`
Purpose: adds Chrome message-pump details to a TrackEvent. Important symbols: `sent_messages_in_queue`, `io_handler_location_iid`. Integration role: optional `TrackEvent.chrome_message_pump`. Risks/study: uses an interned source-location IID, so correct interpretation depends on matching interned data.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_mojo_event_info.proto`
Purpose: identifies Mojo message handling and watcher notifications. Important symbols: interface tags, `ipc_hash`, `mojo_interface_method_iid`, reply flag, payload sizes. Integration role: optional `TrackEvent.chrome_mojo_event_info`. Risks/study: method identity may be unsymbolized and resolved offline; there are multiple size notions (`payload_size`, `data_num_bytes`).

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_process_descriptor.proto`
Purpose: Chrome-specific attributes to pair with a generic `ProcessDescriptor`. Important symbols: `process_type`, `process_priority`, `legacy_sort_index`, `host_app_package_name`, `crash_trace_id`. Integration role: embedded in `TrackDescriptor.chrome_process`. Risks/study: comments emphasize compatibility with Chromium enums without importing them; `crash_trace_id` is correlation-only, not a unique trace ID.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_renderer_scheduler_state.proto`
Purpose: describes renderer scheduler state. Important symbols: global enum `ChromeRAILMode` and `ChromeRendererSchedulerState` with background/hidden flags. Integration role: optional `TrackEvent.chrome_renderer_scheduler_state`. Risks/study: intentionally compact, but semantics are derived from Chromium scheduler policy.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_thread_descriptor.proto`
Purpose: Chrome-specific thread metadata paired with `ThreadDescriptor`. Important symbols: `thread_type`, `legacy_sort_index`, `is_sandboxed_tid`. Integration role: embedded in `TrackDescriptor.chrome_thread`. Risks/study: sandboxed TID semantics are Linux/Chrome-version specific; comments mention M140 introduction.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_user_event.proto`
Purpose: records user-initiated Chrome UI actions. Important symbols: `action` and `action_hash`. Integration role: optional `TrackEvent.chrome_user_event`. Risks/study: hash-only traces may need translation tables to become readable.

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_window_handle_event_info.proto`
Purpose: Windows-specific HWND message metadata for Chrome trace events. Important symbols: `dpi`, `message_id`, `hwnd_ptr`. Integration role: optional `TrackEvent.chrome_window_handle_event_info`. Risks/study: raw window-handle pointer values are platform/debugging oriented, not portable identifiers.

## `sources/perfetto/protos/perfetto/trace/track_event/counter_descriptor.proto`
Purpose: defines metadata for counter tracks. Important symbols: `BuiltinCounterType`, `Unit`, `type`, `categories`, `unit_name`, `unit_multiplier`, `is_incremental`, `y_axis_share_key`. Integration role: embedded in `TrackDescriptor.counter` and interpreted by `TrackEvent.TYPE_COUNTER`. Risks/study: incremental counters are sequence-local and reset on incremental-state clear; built-in counters imply units even if unset.

## `sources/perfetto/protos/perfetto/trace/track_event/debug_annotation.proto`
Purpose: generic nested key/value annotation system for TrackEvents. Important symbols: `DebugAnnotation`, interned/non-interned names and strings, typed scalar values, `proto_value`, repeated `dict_entries`/`array_values`, and deprecated `NestedValue`; plus interned helper messages. Integration role: used in TrackEvents, tests, and extension payloads. Risks/study: comments explicitly mark this as unstable debug data rather than a stable metrics surface; nested encoding rules matter for consumers.

## `sources/perfetto/protos/perfetto/trace/track_event/log_message.proto`
Purpose: TrackEvent payload for structured log lines. Important symbols: `LogMessage` with `source_location_iid`, `body_iid`, `Priority`; interned `LogMessageBody`. Integration role: optional `TrackEvent.log_message`. Risks/study: bodies and source locations are interned elsewhere, so standalone packet interpretation requires interned-data context.

## `sources/perfetto/protos/perfetto/trace/track_event/pixel_modem.proto`
Purpose: simple TrackEvent-side schema for Pixel modem insights. Important symbol: `PixelModemEventInsight.detokenized_message`. Integration role: payload definition for modem-specific track-event extensions or related usage. Risks/study: schema is intentionally opaque; the message is just a string wrapper with no typed fields.

## `sources/perfetto/protos/perfetto/trace/track_event/process_descriptor.proto`
Purpose: generic process metadata for process-scoped tracks. Important symbols: `pid`, `cmdline`, `process_name`, `process_priority`, `start_timestamp_ns`, plus deprecated Chrome-specific fields and `process_labels`. Integration role: embedded in `TrackDescriptor.process`; older `TracePacket.process_descriptor` is deprecated in favor of this. Risks/study: comments separate modern generic fields from legacy compatibility fields; start timestamps are tied to the default trace clock.

## `sources/perfetto/protos/perfetto/trace/track_event/range_of_interest.proto`
Purpose: marks a temporal cut point for TrackEvent ingestion/filtering. Important symbol: `TrackEventRangeOfInterest.start_us`. Integration role: `TracePacket.track_event_range_of_interest`, and `ResetTraceProcessorArgs.drop_track_event_data_before` can reference this concept. Risks/study: it is a processor-side filtering hint, not an event timeline primitive.

## `sources/perfetto/protos/perfetto/trace/track_event/screenshot.proto`
Purpose: embeds screenshot/image payloads in TrackEvents. Important symbols: mutually optional `jpg_image`, `pam_image`, `ppm_image`. Integration role: optional `TrackEvent.screenshot`. Risks/study: schema does not enforce exclusivity or format preference, so producers/consumers need convention.

## `sources/perfetto/protos/perfetto/trace/track_event/source_location.proto`
Purpose: defines interned source-location messages for arbitrary trace annotations. Important symbols: `UnsymbolizedSourceLocation` and `SourceLocation`. Integration role: used by TrackEvent typed args, debug annotations, and compositor scheduler state. Risks/study: comments distinguish symbolized source locations from profiling `Frame`s and note unsymbolized mapping/rel_pc representation.

## `sources/perfetto/protos/perfetto/trace/track_event/task_execution.proto`
Purpose: identifies where a task was posted from. Important symbol: `TaskExecution.posted_from_iid`. Integration role: optional `TrackEvent.task_execution`. Risks/study: it relies on interned `SourceLocation` data rather than inline strings.

## `sources/perfetto/protos/perfetto/trace/track_event/thread_descriptor.proto`
Purpose: generic thread metadata for thread-scoped tracks. Important symbols: `pid`, `tid`, `thread_name`, deprecated Chrome thread type and reference-timestamp/counter fields, plus `legacy_sort_index`. Integration role: embedded in `TrackDescriptor.thread`; older `TracePacket.thread_descriptor` is deprecated. Risks/study: legacy timestamp/counter bases remain for compatibility but comments point to `ClockSnapshot` and extra counters as replacements.

## `sources/perfetto/protos/perfetto/trace/track_event/track_descriptor.proto`
Purpose: defines tracks used by TrackEvents and their hierarchy/merging semantics. Important symbols: `uuid`, `parent_uuid`, name/static-name/atrace-name oneof, `process`, `thread`, `counter`, `disallow_merging_with_system_tracks`, `child_ordering`, `sibling_order_rank`, `SiblingMergeBehavior`, `sibling_merge_key`. Dependencies: imports generic and Chrome process/thread descriptors plus `counter_descriptor.proto`. Integration role: paired with `TrackEvent.track_uuid` to form the stable public instrumentation model. Risks/study: parent/thread/process interaction and sibling-merge rules are complex and heavily documented; this is a major analysis/UI contract.

## `sources/perfetto/protos/perfetto/trace/track_event/track_event.proto`
Purpose: stable public schema for trace events on tracks, plus many Chrome/Android typed arguments and legacy compatibility fields. Important symbols: `TrackEvent` categories/name interning, `Type`, `track_uuid`, counter value fields, extra counters, flow IDs, correlation IDs, inline or interned `Callstack`, `debug_annotations`, typed argument fields, extension range `1000..10000`, legacy timestamp/thread-time/instruction-count encodings, `TrackEventDefaults`, `EventCategory`, `EventName`. Dependencies: imports debug/log/task/chrome/screenshot/source-location schemas. Integration role: primary producer-facing instrumentation ABI and central payload in `TracePacket.track_event`. Risks/study: stable API stops before the typed Chrome/Android fields; flow/correlation/callstack semantics are rich, while legacy fields remain for back-compat only.

## `sources/perfetto/protos/perfetto/trace/track_event/track_event_extensions.json`
Purpose: registry document allocating `TrackEvent` extension-number subranges. Important config: scope is `perfetto.protos.TrackEvent`, global range `[1000, 9999]`, with allocations for Chromium, Android system/vendor, Perfetto GPU, and Perfetto tests. Integration role: governance metadata supporting extension evolution outside the core proto. Risks/study: extension-number coordination is the point; mismatched allocation usage would be an ABI collision.

## `sources/perfetto/protos/perfetto/trace/translation/BUILD.gn`
Purpose: declares translation-table proto build target. Important config: only source is `translation_table.proto`. Integration role: enables codegen for trace-processor translation rule packets. Risk/study note: build is simple; semantics are entirely in the schema.

## `sources/perfetto/protos/perfetto/trace/translation/translation_table.proto`
Purpose: defines rule tables for dehashing/deobfuscating names during trace analysis. Important symbols: `TranslationTable` oneof with `ChromeHistorgramTranslationTable`, `ChromeUserEventTranslationTable`, `ChromePerformanceMarkTranslationTable`, `SliceNameTranslationTable`, `ProcessTrackNameTranslationTable`, `ChromeStudyTranslationTable`. Integration role: `TracePacket.translation_table`. Risks/study: oneof means each packet carries one table type; note the typo in `ChromeHistorgramTranslationTable` is part of the visible ABI.

## `sources/perfetto/protos/perfetto/trace/trigger.proto`
Purpose: records which trigger fired a tracing session and related provenance. Important symbols: `trigger_name`, `producer_name`, `trusted_producer_uid`, `stop_delay_ms`. Integration role: `TracePacket.trigger` and also `clone_snapshot_trigger`. Risks/study: these fields are trace-control metadata, not event payloads from ordinary producers.

## `sources/perfetto/protos/perfetto/trace/ui_state.proto`
Purpose: lets UIs append visualization state to a trace. Important symbols: `timeline_start_ts`, `timeline_end_ts`, nested `HighlightProcess` with `pid` or `cmdline`. Integration role: `TracePacket.ui_state`. Risks/study: comments make clear this is UI convenience data, not canonical trace semantics.

## `sources/perfetto/protos/perfetto/trace_processor/BUILD.gn`
Purpose: declares trace-processor RPC/serialization-related proto libraries. Important config: main target uses generators `cpp`, `lite`, `zero`, depends on common/sql/trace_summary, and sources are expanded from `trace_processor_protos`; additional targets generate `stack.descriptor` and a zero-only `metrics_impl` schema. Integration role: build-time assembly for trace-processor binary interfaces and internal serialization. Risks/study: generator choices matter because some schemas are descriptor-only or protozero-only.

## `sources/perfetto/protos/perfetto/trace_processor/metatrace_categories.proto`
Purpose: enum bitmask for trace-processor metatracing categories. Important symbols: `MetatraceCategories` values like `QUERY_TIMELINE`, `FUNCTION_CALL`, `DB`, plus aliases `NONE` and `ALL`. Integration role: used by trace-processor RPC config (`EnableMetatraceArgs`). Risks/study: comments say it must stay in sync with C++ enum definitions.

## `sources/perfetto/protos/perfetto/trace_processor/metrics_impl.proto`
Purpose: internal wrapper/results schema for trace-processor metric-builder functions. Important symbols: `ProtoBuilderResult`, `RepeatedBuilderResult`, `SingleBuilderResult`. Integration role: internal implementation detail for metric proto construction, not public trace content. Risks/study: comments explicitly say consumers should not rely on this ABI.

## `sources/perfetto/protos/perfetto/trace_processor/proto_files.gni`
Purpose: shared GN variable enumerating trace-processor proto base names. Important config: `trace_processor_protos = ["metatrace_categories", "serialization", "stack", "trace_processor"]`. Integration role: reused by multiple BUILD files for consistent codegen sets. Risks/study: adding/removing entries changes both C++ and UI-side generated proto coverage.

## `sources/perfetto/protos/perfetto/trace_processor/serialization.proto`
Purpose: schema for serializing trace-processor storage internals. Important symbols: `SerializedTraceProcessor`, `SerializedTraceProcessorPacket`, `SerializedColumn`, nested `BitVector`, and `Storage` oneof covering dummy, numeric, string, ID, set-ID, and overlay storage types. Integration role: internal persistence/marshalling of TP table storage. Risks/study: comments explicitly mark it non-API; overlay nesting means recursive decoding is required.

## `sources/perfetto/protos/perfetto/trace_processor/stack.proto`
Purpose: compact representation of a stack for flame charts/pprof-style outputs. Important symbols: `Stack`, nested `Entry` oneof (`name`, `callsite_id`, `annotated_callsite_id`, `frame_id`). Integration role: descriptor-emitted auxiliary schema used by trace-processor outputs. Risks/study: “leaf at index 0” is the key ordering rule, and entries may represent entire callstacks indirectly.

## `sources/perfetto/protos/perfetto/trace_processor/trace_processor.proto`
Purpose: defines the RPC wire protocol and argument/result schemas for trace-processor HTTP/WASM/binary interfaces. Important symbols: `TraceProcessorApiVersion`, `TraceProcessorRpcStream`, `TraceProcessorRpc` with request/response method enum, `QueryArgs/Result`, metric, metatrace, status, reset, SQL package registration, trace summary, summarizer lifecycle messages, and many result wrappers. Dependencies: imports `descriptor.proto`, `metatrace_categories.proto`, and trace-summary file schema. Integration role: this is the public-ish ABI for non-C++ trace-processor integrations. Risks/study: method IDs and message-field allocations are compatibility-sensitive; several reserved IDs document protocol evolution.

## `sources/perfetto/protos/perfetto/trace_summary/BUILD.gn`
Purpose: declares trace-summary proto library and descriptor generation. Important config: sources `file.proto` and `v2_metric.proto`, depends on `../perfetto_sql:@TYPE@`, emits `trace_summary.descriptor`, and restricts generator visibility to specific C++ targets. Integration role: build foundation for summary-spec and summary-output schemas used by trace processor. Risks/study: descriptor artifact is likely consumed reflectively, so root-source choice matters.

## `sources/perfetto/protos/perfetto/trace_summary/file.proto`
Purpose: wrapper schemas for trace-summary specs and outputs. Important symbols: `TraceSummarySpec` with repeated `metric_spec`, `query`, `metric_template_spec`, and `TraceSummary` with repeated `metric_bundles` plus key/value `metadata`. Dependencies: imports structured-query and `v2_metric.proto`. Integration role: input/output envelope for trace summarization RPCs. Risks/study: comments require all fields in `TraceSummarySpec` to be non-packed repeated for concatenation semantics.

## `sources/perfetto/protos/perfetto/trace_summary/v2_metric.proto`
Purpose: detailed specification and output format for “v2” trace metrics and metric templates. Important symbols: `TraceMetricV2Spec`, `DimensionSpec`, `MetricUnit`, `MetricPolarity`, `InternedDimensionSpec`, `TraceMetricV2TemplateSpec`, and output `TraceMetricV2Bundle` with row/value/dimension encodings plus interned-dimension bundles. Dependency: imports `structured_query.proto`. Integration role: core schema for trace-summary metric definitions and results, used by trace-processor summarization APIs. Risks/study: this is conceptually rich and heavily documented; dimension uniqueness, bundling, unit/polarity metadata, and advanced interned-dimension behavior are the main study areas.

## `sources/perfetto/protos/third_party/android/BUILD.gn`
Purpose: builds aggregated Android TrackEvent extension descriptors and a descriptor diff. Important config: `android_extensions_@TYPE@` depends publicly on framework/base and framework/native tracing protos, emits `android_extensions.descriptor`; `protozero_descriptor_diff("extension_descriptor")` subtracts core `trace.descriptor` to generate an extension-only descriptor. Integration role: packaging for Android-specific external extensions to Perfetto trace schemas. Risks/study: descriptor-diff generation is ABI tooling; target/name mismatches would break extension reflection.

## `sources/perfetto/protos/third_party/android/android_extensions.proto`
Purpose: thin wrapper proto that re-exports Android framework tracing extensions. Important config: package `com.android.internal`, public imports of framework/base and framework/native TrackEvent protos, and no own messages. Integration role: umbrella descriptor root for Android extension packs. Risks/study: this file’s main value is transitive inclusion; any compatibility concerns live in the imported external schemas.
