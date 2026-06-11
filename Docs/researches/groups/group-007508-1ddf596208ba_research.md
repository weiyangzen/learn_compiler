## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.cc`
Purpose: main ftrace ingestion/normalization implementation for trace processor. It decodes `FtraceStats`, generic and typed `FtraceEvent` payloads, writes raw rows into `ftrace_event_table`, and fans out selected events into higher-level trackers for slices, counters, thread/process metadata, scheduler state, device power, network, filesystem, memory, GPU, binder, Trusty, and vendor-specific subsystems.

Important symbols/configuration:
- File-local helpers like `GetUfsCmdString`, `GetDpmCallbackEventString`, `ConstructCallbackPhaseName`, `GetMmEventTypeStr`, and `InsertFieldIntoArgs` centralize string/arg conversion.
- `kKernelFunctionFields` marks proto fields whose integer IDs should be resolved through interned kernel symbol tables when filling raw args.
- `FtraceParser::ParseFtraceStats` records begin/end stats, computes deltas, persists setup errors in stats/metadata, and hard-fails on critical ftrace parse ABI errors unless `ignore-ftrace-parse-errors=true` is set in dev flags.
- `MaybeOnFirstFtraceEvent` computes hard-drop and soft-drop timestamps from trace config + metadata; this gates whether events populate only raw storage or also higher-level models.
- `ParseFtraceEvent` is the central dispatcher: decode top-level fields, optionally write raw (`ParseTypedFtraceToRaw` / generic raw), then invoke dedicated parsers by `FtraceEvent::*FieldNumber`.
- The constructor interns a very large set of string IDs, precomputes descriptor field-name lookup tables, and prepares mm/f2fs naming tables to keep hot paths allocation-light.

Dependencies:
- Heavy dependence on `TraceProcessorContext` services: `storage`, `stats_tracker`, `metadata_tracker`, `process_tracker`, `cpu_tracker`, `event_tracker`, `slice_tracker`, `track_tracker`, `track_compressor`, `gpu_tracker`, `thread_state_tracker`.
- Uses many specialized importer trackers (`BinderTracker`, `GenericFtraceTracker`, `PkvmHypervisorCpuTracker`, `FtraceSchedEventTracker`, `SyscallTracker`, `SystraceParser`, `DrmTracker`, `ThermalTracker`, `V4l2Tracker`, etc.).
- Relies on generated pbzero decoders and `ftrace_descriptors` metadata for schema-aware raw ingestion.
- Uses `PacketSequenceStateGeneration` interned data for kernel symbol resolution.

Integration role:
- This is the bridge between low-level ftrace protobuf packets and Perfetto’s typed storage model.
- It supports two parallel outputs:
  - faithful/raw event preservation in `ftrace_event_table` + args
  - semantic higher-level tracks/counters/slices used by UI and metrics
- It also contains compatibility logic for kernel-version-specific event sequences (`CMA`, task state decoding), malformed traces, and vendor driver quirks (`DPU`, suspend/resume, GPU/Trusty/vendor counters).

Risks:
- `ParseFtraceEvent` is a giant switch and hot path; maintainability and regression risk are high when adding new event types.
- `kKernelFunctionFields` lookup is linear on every raw typed event field and is called out as a hot-path TODO.
- Correctness depends on external ordering assumptions: begin/end pairing, per-CPU buffer validity, device PM cookieing by synthesized names, and matching start/end by inode+offset or tag/device IDs.
- Several paths silently skip bad/missing context (`no pid`, missing interned symbols, stale gpu pid, unmatched fs read end, invalid TCP state), which is pragmatic but can hide data loss.
- State machines/maps (`active_wakelock_to_count_`, `active_rpm_tracks_`, suspend bug workaround, CMA migration cache, socket stream mapping) can accumulate subtle mismatch bugs if trace ordering changes.

Study notes:
- Read `ParseFtraceStats`, `MaybeOnFirstFtraceEvent`, `ParseFtraceEvent`, `ParseTypedFtraceToRaw`, and `InternedKernelSymbolOrFallback` first; they define the parser’s contract.
- Then scan the event handlers by subsystem: scheduler/systrace, memory reclaim/CMA/ION, IO/network, suspend/power, Trusty/vendor events.
- Pay attention to the distinction between:
  - `event_tracker->PushCounter`
  - `slice_tracker->Begin/End/Scoped`
  - raw-table insertion via `ArgsTracker`
- The file shows Perfetto’s pattern for progressively lifting raw kernel events into richer semantic models while still preserving original data.

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_parser.h`
Purpose: declaration of `FtraceParser`, its parsing entrypoints, subsystem-specific handlers, and all cached state used while ingesting ftrace packets.

Important symbols/configuration:
- Public API is small: `ParseFtraceStats`, `ParseFtraceEvent`, and compact scheduler helpers `ParseInlineSchedSwitch` / `ParseInlineSchedWaking`.
- Private API mirrors the implementation’s event families; the header serves as a catalog of supported ftrace event types/subsystems.
- Member layout reveals design choices:
  - embedded tracker objects for DRM/GPU/I2C/thermal/video/display/etc.
  - many cached `StringId`s for hot-path arg/category/name reuse
  - per-trace mutable maps for network byte totals, CMA migration info, TCP stream IDs, wakelock refcounts, RPM active tracks, android_fs begin/end matching
  - drop-window state and `preserve_ftrace_buffer_`
- `FtraceMessageStrings` caches raw-table field names per ftrace descriptor; `MmEventCounterNames` caches string IDs for mm counter series.

Dependencies:
- Depends on common importer infrastructure, generated descriptor metadata, pbzero field API, tracker types, and trace storage/context types.
- Requires `PacketSequenceStateGeneration` for symbolized fields.

Integration role:
- Defines the parser as a long-lived context-owned component that orchestrates many narrower trackers but retains cross-event state locally when pairing or aggregation is parser-specific.
- The header makes clear that some functionality is delegated out (e.g. DRM, V4L2), while many event families remain implemented directly here.

Risks:
- Large private surface makes the class hard to reason about and expensive to evolve.
- State is spread across many unrelated maps/counters, so thread safety is clearly not a goal; this parser assumes single-threaded trace ingestion.
- Header/implementation drift is a maintenance risk in a class with this many specialized parse functions.

Study notes:
- Use the member list as a map of which event families are first-class in this importer.
- The cached state fields at the bottom are the quickest way to identify which events need cross-packet correlation versus pure one-shot decoding.
- Compare this header with `ftrace_parser.cc` when tracing a specific event path; the method names are direct.

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.cc`
Purpose: specialized scheduler-event normalizer for `sched_switch` and compact `sched_switch`/`sched_waking` encodings. It translates raw scheduler transitions into raw ftrace rows, sched slices, and thread-state updates.

Important symbols/configuration:
- Constructor preloads descriptor-derived `StringId` arrays for `sched_switch` and `sched_waking` fields; raw insertion later relies on proto field order.
- `PushSchedSwitch` handles normal decoded events:
  - updates next/prev thread names
  - closes prior per-CPU pending sched slice
  - inserts raw ftrace event
  - opens next sched slice
  - pushes thread-state transition
- `PushSchedSwitchCompact` reconstructs missing `prev_*` fields from `SchedEventState`; first event per CPU is intentionally skipped for slice construction because context is incomplete.
- `PushSchedWakingCompact` infers the emitting thread (`common_pid`) from per-CPU sched state and can emit raw-only or raw+thread-state results.
- `TaskStateToStringId` converts Linux raw prev-state bits via `TaskState::FromRawPrevState`, using kernel version from `SystemInfoTracker`.

Dependencies:
- Uses `ProcessTracker`, `SchedEventTracker`, `ThreadStateTracker`, `StatsTracker`, `CpuTracker`, and `TraceStorage`.
- Depends on `SchedEventState` as per-CPU pending state memory and on `ftrace_descriptors` for schema metadata.

Integration role:
- This file is the scheduler-specific complement to `FtraceParser`: `FtraceParser` dispatches sched events here instead of handling all slice/thread-state bookkeeping itself.
- It ensures scheduler events populate three layers consistently:
  - raw `ftrace_event_table`
  - `sched_slice_table`
  - thread-state transitions / waking events

Risks:
- Compact decoding assumes event continuity and valid prior per-CPU state; early loss or disabled `sched_switch` causes skipped compact waking/switch events.
- Pending-slice closure depends on matching `prev_pid` against remembered `last_pid`; mismatches are only counted in stats.
- Raw-field insertion order is semantically important and easy to break if proto schemas evolve.

Study notes:
- This file is much smaller than `ftrace_parser.cc` and captures a reusable Perfetto pattern: keep subsystem-specific temporal logic in a dedicated tracker rather than in the generic parser.
- Follow `PushSchedSwitch` first, then `PushSchedSwitchCompact`; the compact path explains what state must be reconstructed when trace encoding is optimized.

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.h`
Purpose: interface for the scheduler-event tracker used by ftrace import. It exposes normal and compact sched ingestion APIs and stores per-CPU scheduler reconstruction state.

Important symbols/configuration:
- `GetOrCreate` caches the tracker on `TraceProcessorContext`.
- Public methods are narrowly scoped:
  - `PushSchedSwitch`
  - `AddRawSchedSwitchEvent`
  - `PushSchedSwitchCompact`
  - `PushSchedWakingCompact`
- `sched_switch_field_ids_` / `sched_waking_field_ids_` and `*_id_` members show that raw-table emission is descriptor-driven, not hardcoded string literals.
- `SchedEventState sched_event_state_` is the key internal state for reconstructing pending per-CPU scheduling context.

Dependencies:
- Context, storage IDs, and shared `SchedEventState`.
- Inherits `Destructible`, matching other context-owned importer components.

Integration role:
- Encapsulates scheduling-specific state transitions behind a tiny API so `FtraceParser` can delegate scheduler handling cleanly.
- The header also shows intended extensibility: `PushSchedSwitch` is virtual for testing.

Risks:
- Because raw addition is public, callers must preserve invariants around field ordering and pending sched state.
- The interface assumes caller already decoded or reconstructed enough event fields; misuse could desynchronize raw/sched/thread-state outputs.

Study notes:
- Read this header before the `.cc` to understand the split between normal and compact sched encodings.
- The `kSchedSwitchMaxFieldId` and `kSchedWakingMaxFieldId` constants are small but important: they encode schema expectations enforced at construction.

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker_unittest.cc`
Purpose: focused unit tests for core `FtraceSchedEventTracker` behavior around sched slice creation/duration and thread/process association updates.

Important symbols/configuration:
- Test fixture manually builds a minimal `TraceProcessorContext` with storage plus trackers required by `FtraceSchedEventTracker`.
- `InsertSecondSched` verifies that the second `sched_switch` closes the first sched slice, assigns thread name, and yields expected duration.
- `InsertThirdSched_SameThread` exercises repeated alternation between two threads and checks cumulative row count, durations, and reuse of the same `utid`.
- `UpdateThreadMatch` verifies that later `ProcessTracker::UpdateThread` association still leaves the thread/process tables in a consistent state after scheduler events.

Dependencies:
- Relies on real `TraceStorage`, `ProcessTracker`, `CpuTracker`, `SchedEventTracker`, `EventTracker`, and `StatsTracker`; this is closer to an integration-style unit test than a pure mock-based test.

Integration role:
- Validates the most critical contract of the scheduler importer: sched events must produce stable thread identities and correctly bounded `sched_slice_table` entries.
- Also demonstrates the minimum context wiring required for this tracker to operate.

Risks:
- Coverage is narrow: no compact sched paths, no stats/mismatch handling, no invalid task state handling, and no raw `ftrace_event_table` verification.
- Tests assume specific storage row ordering and implicit `utid` allocation, which is useful but somewhat brittle if storage internals change.

Study notes:
- Good entry point for understanding expected scheduler semantics before reading implementation.
- The fixture setup clarifies which context services are essential versus incidental for this tracker.
