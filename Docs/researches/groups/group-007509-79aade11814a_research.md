## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.cc`
- Purpose: front-end tokenizer for `FtraceEventBundle`; validates bundle CPU/clock metadata, tokenizes compact sched data and individual ftrace events, and forwards normalized `FtraceData` into `ProtoImporterModuleContext`.
- Important symbols: `TryFastParseFtraceEventId` is a hot-path varint parser that speculates on `timestamp -> pid -> event tag` layout; `TokenizeFtraceBundle` handles CPU bounds, loss stats, generic descriptors, and first-bundle metadata; `TokenizeFtraceEvent` fast-parses timestamp/event id, converts clock time once, then dispatches special cases (`gpu_work_period`, `thermal_exynos_acpm_bulk`, `param_set_value_cpm`, `fwtp_perfetto_counter`, `fwtp_perfetto_slice`) or the generic queue path. `HandleFtraceClockSnapshot` maps `FtraceClock` to `ClockTracker::ClockId`, including sequence-scoped clocks for `GLOBAL`/`LOCAL`.
- Dependencies/integration: tightly coupled to `ClockTracker`, `MetadataTracker`, `StatsTracker`, `TraceStorage`, `PacketSequenceStateGeneration`, `GenericFtraceTracker`, and pbzero decoders for ftrace bundle/event payloads. Compact sched paths emit `InlineSchedSwitch/Waking` directly via `module_context_`.
- Risks/study notes: correctness depends on clock conversion and nested-event timestamp overrides; some special handlers trust embedded timestamps without additional conversion. Error handling is mostly stat increments plus early return, so malformed traces can silently drop events. First-bundle metadata only updates on earliest per-CPU observation visible here.

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.h`
- Purpose: declares the tokenizer surface and the special-case helpers used to normalize raw ftrace bundle/event bytes before full parsing.
- Important symbols: `TokenizeFtraceBundle` is the public entry; private helpers split generic event tokenization, compact sched decoding, clock snapshot handling, and per-tracepoint timestamp extraction. `DlogWithLimit` rate-limits debug logging via a static atomic counter.
- Dependencies/integration: stores `TraceProcessorContext`, `ProtoImporterModuleContext`, and `GenericFtraceTracker` pointers, plus tokenizer state `latest_ftrace_clock_snapshot_ts_` and `per_cpu_seen_first_bundle_`.
- Risks/study notes: header exposes stateful behavior; the per-instance vectors/counters mean ordering matters and reuse across traces would need reinitialization.

## `sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.cc`
- Purpose: registers runtime ftrace descriptors for unknown tracepoints and optionally interprets a subset as “kernel track events” that map to slices/counters.
- Important symbols: `AddDescriptor` validates descriptor field count/type and interns field names/types into `GenericEvent`; `MatchTrackEventTemplate` looks for convention-driven fields such as `track_event_type`, `slice_name`, `counter_value`, `scope_tgid`, `scope_cpu`, or `scope_*`; `MaybeParseAsTrackEvent` resolves scope to thread/process/cpu/custom tracks and emits begin/end/instant slices or counters.
- Dependencies/integration: depends on descriptor pbzero types, `TraceStorage` string interning, `ProcessTracker`, `TrackTracker`, `SliceTracker`, `EventTracker`, and stats. Track blueprints encode the UI/storage identity for generated kernel track-event rows.
- Risks/study notes: descriptor rejection is strict (`>32` fields, unsupported schema type), so traces using richer schemas are ignored. Parsing assumes simple varint scope/value encodings and trusts some semantic fields (`tgid`, `cpu`) without further validation.

## `sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.h`
- Purpose: type definitions and API for dynamic/generic ftrace event support between tokenizer and parser.
- Important symbols: `kGenericEvtProtoMinPbFieldId` defines the reserved field-id range; `GenericField` and `GenericEvent` capture runtime schema; `KernelTrackEvent` stores the matched template needed for later interpretation.
- Dependencies/integration: uses `base::FlatHashMap` keyed by ftrace proto field id and reuses `protozero::ProtoDecoder` for later payload inspection.
- Risks/study notes: `GetEvent` can return `nullptr`; callers must treat missing descriptors as malformed trace state rather than guaranteed absence.

## `sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.cc`
- Purpose: parses `gpu_work_period` ftrace payloads into GPU-scoped slices representing work duration and active fraction.
- Important symbols: `ParseGpuWorkPeriodEvent` builds an `android_gpu_work_period` slice track keyed by GPU, GPU id, and UID; computes `duration` from start/end timestamps; stores `active_duration` into `thread_dur` and uses a formatted percentage string as slice name.
- Dependencies/integration: uses `GpuTracker`, `TrackTracker`, `SliceTracker`, `ImportLogsTracker`, slice tables, and pbzero power tracepoint definitions.
- Risks/study notes: negative duration is treated as parser error with structured args; otherwise the code trusts protobuf fields and does not clamp active percentage or verify `active_duration <= duration`.

## `sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.h`
- Purpose: small tracker interface for GPU work-period event parsing.
- Important symbols: only public API is `ParseGpuWorkPeriodEvent`; cached `StringId`s exist solely for import-log argument keys.
- Dependencies/integration: requires `TraceProcessorContext` and `protozero::ConstBytes`.
- Risks/study notes: no visible state reset or validation helpers; all semantics live in the `.cc`.

## `sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.cc`
- Purpose: converts F2FS iostat and iostat-latency tracepoints into per-device counters.
- Important symbols: `GetRawDeviceName` derives `major:minor` from `dev`; `ParseF2fsIostat` and `ParseF2fsIostatLatency` each define a `CounterBlueprint` and emit many named counters through a shared `push_counter` lambda.
- Dependencies/integration: uses pbzero `f2fs` events, `TrackTracker`, `EventTracker`, and string formatting helpers. Counter track names are generated from device plus semantic counter key.
- Risks/study notes: device extraction only uses low/high 8-bit chunks, matching the visible implementation but potentially lossy for wider Linux device encodings. Every metric becomes an independent counter series; cardinality can grow with device count.

## `sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.h`
- Purpose: declares the F2FS iostat parser entry points.
- Important symbols: `ParseF2fsIostat` and `ParseF2fsIostatLatency`; context is immutable after construction.
- Dependencies/integration: minimal wrapper over `TraceProcessorContext`.
- Risks/study notes: all naming/unit choices are embedded in implementation; header gives no abstraction beyond event dispatch.

## `sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.cc`
- Purpose: handles selected Mali GPU interrupt and MCU-state tracepoints, turning them into slices on CPU or global Mali tracks.
- Important symbols: constructor interns many string ids and pre-registers a contiguous MCU state field-id range via `RegisterMcuState`; `ParseMaliGpuIrqEvent` dispatches CSF interrupt start/end to a per-CPU `cpu_mali_irq` track; `ParseMaliGpuMcuStateEvent` maintains a single `mali_mcu_state` slice by ending the prior state and beginning the new one.
- Dependencies/integration: relies on `TrackTracker`, `SliceTracker`, `StatsTracker`, and pbzero Mali event types. `ParseMaliCSFInterruptStart/End` attach `info_val` args to the slice lifecycle.
- Risks/study notes: several interned IDs (`mali_KCPU_*`) are not used in the visible code, suggesting either partial feature coverage or dead state. MCU state tracking assumes single linear state progression; overlapping or missing events are not repaired beyond stats.

## `sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.h`
- Purpose: API and state layout for Mali-specific event parsing.
- Important symbols: `kFirstMcuStateId`/`kLastMcuStateId` define the valid MCU state field-id interval; `mcu_state_names_` is an indexed lookup table keyed by `field_id - kFirstMcuStateId`.
- Dependencies/integration: depends on generated ftrace descriptors and `TrackId`/`StringId` storage types.
- Risks/study notes: `ParseMaliGpuMcuStateEvent` requires field ids inside the contiguous range; out-of-range ids are fatal in implementation.

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.cc`
- Purpose: Pixel display-specific tracker for DPU timeout/missing/vblank IRQ tracepoints, mapping them to slices with structured args.
- Important symbols: each `ParseDpuDisp*` method builds or reuses a `SliceBlueprint` keyed by panel/display id and creates zero-duration scoped slices for anomalies, while `ParseDpuDispVblankIrqEnable` opens/closes a duration slice based on `enable()`.
- Dependencies/integration: uses pbzero `dpu` events, `TrackTracker`, `SliceTracker`, and `Variadic` args. Cached string ids define slice names and arg keys.
- Risks/study notes: visible code mixes `display_id`, `id`, and `output_id` concepts; vblank blueprint dimension name says `display_id` but track is interned with `output_id()`. Timeout/missing events are instantaneous and preserve raw payload only as args.

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.h`
- Purpose: declares Pixel display tracker entry points and caches static string ids for names/args.
- Important symbols: five parser methods correspond one-to-one with supported DPU ftrace events.
- Dependencies/integration: depends on `protozero::ConstBytes` via included descriptors utility and storage types.
- Risks/study notes: state is only interned ids; sequencing logic lives entirely in `.cc`.

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.cc`
- Purpose: tracks Pixel memory-management `kswapd` efficiency as slices on the waking thread’s track.
- Important symbols: `ParsePixelMmKswapdWake` begins a `kswapd_efficiency` slice on the thread track; `ParsePixelMmKswapdDone` ends it and attaches pages scanned/reclaimed/allocated plus rounded efficiency percentage when available.
- Dependencies/integration: uses `ProcessTracker`, `TrackTracker`, `SliceTracker`, and pbzero `pixel_mm` event decoding.
- Risks/study notes: efficiency divides reclaimed by scanned only when both fields exist, but there is no explicit zero-denominator guard in the visible code. Matching relies on thread-local begin/end ordering.

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.h`
- Purpose: interface for the Pixel kswapd slice tracker.
- Important symbols: two-event lifecycle API, with cached `StringId`s for slice/arg names.
- Dependencies/integration: minimal dependency surface besides `TraceProcessorContext`.
- Risks/study notes: no public reset or validation API; incomplete wake/done pairs will be left to generic slice-tracker behavior.

## `sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.cc`
- Purpose: groups pKVM/hypervisor ftrace events into per-CPU “hypervisor residency” slices and annotates those slices with reason-specific arguments.
- Important symbols: `IsPkvmHypervisorEvent` is a field-id classifier; `ParseHypEvent` dispatches enter/exit and various reason payloads; `ParseHypEnter/Exit` begin/end the `pkvm_hypervisor` slice, while `ParseHostHcall`, `ParseHostSmc`, `ParseHostMemAbort`, `ParseHostFfaCall`, `ParseIommuIdmap`, `ParsePsciMemProtect`, `ParseIommuIdmapComplete`, and `ParseVcuIllegalTrap` add typed args to the open slice.
- Dependencies/integration: depends on multiple pbzero schemas (`hyp`, `hypervisor`), `TrackTracker`, `SliceTracker`, and string interning for common arg names.
- Risks/study notes: comments acknowledge bad-event cases like duplicate enter/exit are not handled. Argument attachment assumes a matching open slice exists on the CPU track.

## `sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.h`
- Purpose: declares the hypervisor event classifier/parser and its interned arg-name state.
- Important symbols: `ParseHypEvent` takes CPU, timestamp, event id, and payload; `IsPkvmHypervisorEvent` is meant for upstream dispatch filtering.
- Dependencies/integration: uses `protozero::ConstBytes`, `StringId`, and `TraceProcessorContext`.
- Risks/study notes: header typo `cput` in `ParseHypEvent` parameter name is harmless ABI-wise but signals low-level interface drift.

## `sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.cc`
- Purpose: maps Linux RSS/swap accounting tracepoints into process/thread counters, with special handling for `mm_id` ownership.
- Important symbols: `ParseRssStat` overloads decode both `rss_stat` and `rss_stat_throttled`; `GetProcessMemoryKey` maps numeric members to logical series names; `FindUtidForMmId` maintains `mm_id -> utid` and handles `curr` semantics, including stale-thread cleanup.
- Dependencies/integration: uses `ProcessTracker`, `EventTracker::PushProcessCounterForThread`, `StatsTracker`, and pbzero `kmem`/synthetic schemas.
- Risks/study notes: unknown `member` falls through to `"unknown"` in helper, but caller still checks falsiness, so visible implementation will never hit `rss_stat_unknown_keys`; unknown members instead become an `"unknown"` counter series. Mapping correctness depends on observing `curr=true` events before `curr=false` consumers.

## `sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.h`
- Purpose: declares RSS-stat parsing APIs and the `mm_id` association cache.
- Important symbols: `FindUtidForMmId` is the private resolver backing the higher-level parse methods.
- Dependencies/integration: stores `base::FlatHashMap<int64_t, UniqueTid>` and uses `protozero::ConstBytes`.
- Risks/study notes: cached ownership is stateful across the trace; header makes clear this tracker is not purely functional.

## `sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.cc`
- Purpose: converts generic thermal and Samsung Exynos ACPM thermal events into temperature/cooling counters.
- Important symbols: static zone-name table `kAcpmThermalZones`; `ParseThermalTemperature` and `ParseCdevUpdate` use common predefined track blueprints; `ParseThermalExynosAcpmBulk` and `ParseThermalExynosAcpmHighOverhead` emit two counters each (temperature and cooling state) and attach `thermal_zone_id`.
- Dependencies/integration: relies on `TrackTracker`, `EventTracker`, `ArgsTracker`, stats, and pbzero `thermal` / `thermal_exynos` payloads.
- Risks/study notes: Exynos bulk path ignores external event timestamp and uses embedded `event.timestamp()` directly, unlike `HighOverhead` which uses the caller timestamp; this asymmetry matters when studying clock provenance. Zone ids outside the fixed 7-element table are dropped with stats only.

## `sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.h`
- Purpose: declares the supported thermal parser entry points.
- Important symbols: four parse methods correspond to standard temperature/cdev plus two Exynos-specific variants.
- Dependencies/integration: depends on descriptors utility for `protozero::ConstBytes`.
- Risks/study notes: timestamp sourcing is not obvious from the header; must inspect implementation for the embedded-timestamp special case.

## `sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.cc`
- Purpose: parses V4L2 and vb2 buffer lifecycle tracepoints into per-thread instant slices and links queue/dequeue pairs with flows.
- Important symbols: `ParseV4l2Event` decodes six tracepoint variants into a shared `BufferEvent`; `AddSlice` creates a zero-duration slice on the thread track; `queued_buffers_` maps a Murmur hash of `{minor, sequence, type, index}` to the `QBUF` slice so `DQBUF` can attach a flow. Helper structs map enum values (`type`, `field`, `timecode_type`) and stringify flag bitmasks.
- Dependencies/integration: uses `ProcessTracker`, `SliceTracker`, `FlowTracker`, `TrackTracker`, `TraceStorage`, and pbzero V4L2 schemas.
- Risks/study notes: only `V4l2Qbuf/Dqbuf` participate in flow pairing; vb2 variants just emit slices. Stringification of flags is recomputed per event and unknown enum values return `kNullStringId`, so consumers must tolerate missing textual decoding.

## `sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.h`
- Purpose: declares the V4L2 tracker, buffer event schema, enum-string tables, and queued-buffer state.
- Important symbols: `BufferEvent` is the normalized payload shape; nested `*StringIds` structs cache interned labels and mapping logic; `QueuedBuffer` holds the originating queue slice id.
- Dependencies/integration: inherits `Destructible`, signaling ownership via `TraceProcessorContext` component infrastructure.
- Risks/study notes: hash-based queue matching depends on the chosen tuple and ignores PID/timestamp, so collisions or reused sequence/index tuples across devices are only mitigated by including `minor`.

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.cc`
- Purpose: turns virtio-gpu command queue/response events into queue-depth counters, per-seqno slices, and response latency counters.
- Important symbols: local `virtio_gpu_ctrl_type` enum plus `virtio_gpu_ctrl_name` translate command ids to display names; `VirtioGpuQueue` manages per-queue counters and seqno start timestamps; `HandleCmdQueue` begins a compressed slice and records latency start only for unfenced commands, while `HandleCmdResponse` ends the slice and emits latency.
- Dependencies/integration: uses `TrackCompressor`, `TrackTracker`, `SliceTracker`, `EventTracker`, and pbzero `virtio_gpu` events. Top-level tracker owns separate `"Control"` and `"Cursor"` queue handlers and dispatches by payload `name()`.
- Risks/study notes: unknown command ids yield empty slice names. Fenced commands intentionally skip latency accounting, so queue visualization and latency series cover different subsets.

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.h`
- Purpose: public API and nested queue-state class for virtio-gpu parsing.
- Important symbols: `VirtioGpuQueue::start_timestamps_` tracks outstanding unfenced seqnos; top-level `ParseVirtioGpu` is field-id dispatch.
- Dependencies/integration: depends on `base::StringView`, `FlatHashMap`, and storage types.
- Risks/study notes: queue-local state means reordering across control/cursor queues is isolated, but unmatched responses simply disappear after a slice end attempt.

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.cc`
- Purpose: parses virtio-video queue and command events into compressed tracks, resource queue slices, and fixed-duration command/request markers.
- Important symbols: `kQueueEventBlueprint` scopes queue slices by `(stream_id, queue_type)` and `resource_id`; `kCommandBlueprint` scopes synthetic request/response command slices by `(stream_id, is_response)`; `command_names_` maps command ids to interned names; `AddCommandSliceArgs` attaches stream/resource/queue/data-size/timestamp metadata to resource queue completion.
- Dependencies/integration: uses `TrackCompressor`, `SliceTracker`, `TrackTracker`, args insertion, and pbzero `virtio_video` events.
- Risks/study notes: command events do not pair begin/end; they are emitted as fixed `kVirtioVideoCmdDuration` scoped slices. Unknown queue or command types degrade to `"Unknown"` rather than erroring.

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.h`
- Purpose: declaration of the virtio-video parser and its cached metadata ids.
- Important symbols: `FieldsStringIds` centralizes arg-key interning; `command_names_` stores command id to display name mapping.
- Dependencies/integration: inherits `Destructible`; uses generated decoder type in `AddCommandSliceArgs`.
- Risks/study notes: visible API has no PID input because implementation models queue/command activity by stream/queue, not by thread/process.

## `sources/perfetto/src/trace_processor/importers/fuchsia/BUILD.gn`
- Purpose: GN build graph for the Fuchsia trace importer subset, split into `minimal`, `full`, `fuchsia_record`, and `unittests`.
- Important symbols/configuration: `minimal` exports only `fuchsia_trace_utils.h` plus `:fuchsia_record`; `full` adds parser/tokenizer/utils implementation and depends on sorter, tables, types, common importer code, and proto importer pieces; `perfetto_unittest_source_set("unittests")` pulls in many zero-copy proto targets and explicitly depends on `../ftrace:full` and `../proto:*`.
- Dependencies/integration: shows the Fuchsia importer is layered so low-level record/util logic can be built without the full parser/tokenizer. Test target is cross-importer and exercises interop with proto/ftrace modules.
- Risks/study notes: only sources named here are part of this subset’s build; adding new Fuchsia importer files requires touching the appropriate source set.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_parser_unittest.cc`
- Purpose: unit tests for Fuchsia trace tokenization/parsing, including raw FXT event decoding, embedded Perfetto proto blobs, and scheduler state/waker handling.
- Important symbols: extensive `TraceProcessorContext` test harness setup with mocks for sched/event/process trackers; `Tokenize()` serializes `trace_bytes_` into a `TraceBlobView` and feeds `FuchsiaTraceTokenizer`; tests cover corrupted traces, inline instant events, boolean args, embedded proto packets, scheduler wake/switch records, and waker attribution into `thread_state_table`.
- Dependencies/integration: validates interaction among tokenizer, sorter, parser, clock tracker, storage tables, and mocked trackers. The `FxtWithProtos` case is especially important because it shows Fuchsia import can encapsulate Perfetto `TracePacket`s and rely on shared proto importer infrastructure.
- Risks/study notes: tests assert stats remain zero for many happy paths, so these counters are part of the intended contract. This file is also the best visible spec for expected scheduler semantics like `waker_utid`/`waker_id`.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.cc`
- Purpose: simple storage for a reordered Fuchsia record plus the subset of string/thread-table entries needed to interpret it later.
- Important symbols: `InsertString`/`GetString` and `InsertThread`/`GetThread` use linear vectors of table entries; `ticks_per_second_` defaults to `1e9`.
- Dependencies/integration: works with `StringPool::Id`, `TraceBlobView`, and `FuchsiaTraceParser`/tokenizer.
- Risks/study notes: lookups are O(n) over local vectors, which is acceptable only if each record carries few referenced table entries. Missing lookups return default-constructed ids/info rather than explicit errors.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.h`
- Purpose: declares `FuchsiaRecord` and `FuchsiaThreadInfo`, the handoff object used after tokenization/reordering.
- Important symbols: `record_view_` owns the binary record bytes; nested `StringTableEntry` and `ThreadTableEntry` preserve only referenced table rows; `set_ticks_per_second` allows per-provider timestamp scaling.
- Dependencies/integration: positioned explicitly as the state needed “after arbitrary reordering,” matching `TraceSorter` usage in the parser.
- Risks/study notes: API exposes mutable `TraceBlobView*`; callers can mutate record view state if careless.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.cc`
- Purpose: full parser for Fuchsia FXT records after tokenization/sorting, translating event and scheduler records into Perfetto slices, counters, flows, sched slices, and thread-state rows.
- Important symbols: `ParseArgs` decodes FXT arg headers/types and supports inline or indexed strings; `Parse` branches on record type (`kEvent`, `kSchedulerEvent`) and event subtype, converting timestamps via `RecordCursor`; event handling covers instant/counter/duration/async/flow forms, while scheduler handling supports legacy context switches, modern context switches, and thread wakeups. `SwitchFrom`, `SwitchTo`, and `Wake` manage per-thread open rows in `sched_slice_table` and `thread_state_table`, including `waker_utid` and `waker_id`.
- Dependencies/integration: depends on `FuchsiaRecord`, `fuchsia_trace_utils`, `ProcessTracker`, `SliceTracker`, `FlowTracker`, `CpuTracker`, `TrackTracker`, `TrackCompressor`, stats, and storage tables. The counter path uses a dedicated `fuchsia_counter` blueprint keyed by process and trace-derived name.
- Risks/study notes: parser is stateful via `threads_`; out-of-order scheduler records would corrupt durations. Non-numeric FXT counter args increment stats and are skipped. Unknown record types hit `DFATAL`; unknown scheduler event types are only logged/skipped.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.h`
- Purpose: class declaration for the sorted Fuchsia parser and its per-thread scheduler state.
- Important symbols: nested `Thread` caches `last_ts`, open sched-slice row, and open thread-state row; `Arg` wraps parsed FXT argument name/value; `ParseArgs` is a reusable static utility shared with tokenization logic.
- Dependencies/integration: derives from `TraceSorter::Sink<FuchsiaRecord, FuchsiaTraceParser>`, which is the key integration point between tokenization and sorted parsing.
- Risks/study notes: `threads_` is keyed by raw `uint64_t tid`, not `UniqueTid`, so lifecycle resolution happens lazily through `ProcessTracker` during parse rather than at tokenization time.
