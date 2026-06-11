## `sources/perfetto/protos/perfetto/trace/perfetto_trace.proto` (chunk)

**Purpose**  
This chunk is the core schema surface for Perfetto trace payloads. It bundles many logical `.proto` files into one generated trace schema: GPU events, profiling/callstacks, Chrome track-event typed args, interned data tables, packet defaults, system/process stats, and the top-level `TracePacket`/`Trace` container. The dominant role is ABI stability: producers emit these messages, and trace readers/processors reconstruct higher-level timelines from them.

**Important symbols and configuration**
- `TrackEvent`: the main stable event API. Key fields are categories/name, `type`, `track_uuid`, counter values, flows, correlation IDs, callstacks, debug annotations, and many typed Chrome/Android arguments. It still carries legacy timestamp/thread-time fields and `LegacyEvent` for backward compatibility.
- `TrackDescriptor`: defines the identity and hierarchy of tracks. Important semantics include `uuid`, `parent_uuid`, process/thread association, counter tracks, child ordering, and sibling merge behavior. This schema controls how UI and trace processor group tracks.
- `CounterDescriptor`: configures counter tracks, including built-in counter types, units, incrementality, and shared Y-axis behavior.
- `InternedData`: sequence-scoped interning tables for names, source locations, mappings, callstacks, GPU specs, Vulkan keys, correlation strings, etc. Many other messages in this chunk depend on these IIDs being valid.
- `TracePacketDefaults` / `TrackEventDefaults` / `PerfSampleDefaults`: per-sequence defaults that shrink encoded size and make parsing depend on incremental sequence state.
- `TracePacket`: the root union for nearly every trace payload type. It multiplexes stable public APIs (`track_event`, `track_descriptor`) with many producer-specific payloads (`process_tree`, `profile_packet`, `gpu_render_stage_event`, `perf_sample`, `sys_stats`, `journald_event`, etc.).
- `Trace`: just `repeated TracePacket packet = 1`; the real semantics live in `TracePacket`.

**Major schema areas visible in this chunk**
- **GPU tracing**
  - `GpuCounterEvent`, `InternedGpuCounterDescriptor`, `GpuRenderStageEvent`, `InternedGraphicsContext`, `InternedGpuRenderStageSpecification`, `InternedComputeKernel`, `GpuLog`, `GpuMemTotalEvent`, `VulkanApiEvent`, `VulkanMemoryEvent`.
  - `GpuRenderStageEvent` is especially rich: queue/stage interning, Vulkan handles, submission correlation, event wait edges, kernel launch metadata, and deprecated inline specifications.
- **Profiling and symbolization**
  - `InternedString`, `Mapping`, `Frame`, `Callstack`, `ModuleSymbols`, `ProfilePacket`, `StreamingProfilePacket`, `PerfSample`, `HeapGraph`, `SmapsPacket`, `DeobfuscationMapping`, `ArtProcessMetadata`.
  - These messages separate symbol tables, mappings, frames, and samples so large traces can reuse IDs instead of repeating strings.
- **Track-event typed arguments**
  - `DebugAnnotation`, `LogMessage`, `SourceLocation`, `TaskExecution`, and many Chrome-specific payloads (`ChromeCompositorSchedulerState`, `ChromeLatencyInfo`, `ChromeMojoEventInfo`, etc.).
  - `DebugAnnotation` supports both nested dict/array structures and embedded arbitrary proto payloads, but comments explicitly frame it as unstable/debug-oriented.
- **System/process/device data**
  - `ProcessStats`, `ProcessTree`, `SysStats`, `CpuInfo`, `GpuInfo`, `InterruptInfo`, `BatteryCounters`, `PowerRails`, `AndroidEnergyEstimationBreakdown`, `EntityStateResidency`, `SystemdJournaldEvent`.
  - These are mostly producer snapshots/counters rather than track events.
- **Translation and UI helpers**
  - `TranslationTable`, `UiState`, `Trigger`, `TraceProvenance`, `TracingServiceEvent`.

**Dependencies and integration role**
- This schema is tightly integrated through **IIDs + packet sequence state**. `InternedData` is only valid within a `trusted_packet_sequence_id`, and `TracePacket.sequence_flags`/`previous_packet_dropped` define when consumers must discard prior interning/defaults.
- `TrackEvent` depends on prior or same-sequence `TrackDescriptor`, `InternedData`, and optionally `TracePacketDefaults`.
- Profiling messages (`ProfilePacket`, `PerfSample`) depend on the shared `Mapping`/`Frame`/`Callstack` model also reused elsewhere.
- GPU messages integrate through both direct fields and shared intern tables in `InternedData`.
- `TracePacket` is the schema choke point: every producer-specific message becomes a packet payload here, so field numbers and oneof membership are compatibility-critical.

**Risks**
- **ABI break risk is high**: field numbers, `oneof` layouts, reserved IDs, and deprecated compatibility paths must remain stable.
- **Incremental-state fragility**: if packets are dropped, consumers must wait for `SEQ_INCREMENTAL_STATE_CLEARED`; otherwise IIDs/defaults become invalid and decoding can silently mis-associate names, callstacks, or counters.
- **Dual-path compatibility burden**: many messages support both interned and inline variants, plus deprecated legacy fields. Writers/readers must handle mutually exclusive choices correctly.
- **Track semantics are subtle**: `parent_uuid`, thread/process association, merge behavior, and counter-track rules affect both UI nesting and trace-processor analysis.
- **Packed/repeated structure coupling**: messages like `PackedSmaps` require aligned repeated arrays; malformed producers can create structurally valid but semantically inconsistent data.

**Study notes**
- Start from `TracePacket` and `TrackEvent`; they define the main ingestion model.
- Then read `TrackDescriptor`, `CounterDescriptor`, `InternedData`, and `TracePacketDefaults` together; they explain most cross-packet parsing rules.
- For profiling, follow `Mapping -> Frame -> Callstack -> ProfilePacket/PerfSample`.
- For GPU flows, follow `InternedGpu*` tables together with `GpuRenderStageEvent` and `GpuCounterEvent`.
- Treat comments about deprecation and sequence semantics as part of the contract, not documentation fluff.
