## `sources/perfetto/protos/perfetto/trace/perfetto_trace.proto`

Partial chunk of a large Perfetto trace schema aggregate. The visible code is almost entirely protobuf message/enum definitions, with `// Begin` / `// End` markers showing many source proto fragments merged into this file. It defines trace payload contracts for Android, Chrome/V8, ETW, evdev, ftrace, generic kernel, filesystem, and GPU-related data.

**Purpose**

This file is the schema surface for serialized Perfetto trace packets. The visible chunk describes how runtime telemetry is encoded: Android camera/session stats, SurfaceFlinger frame/layer/transaction state, Chrome metadata and legacy trace events, V8 generated code records, Windows ETW events, Linux evdev input state, ftrace kernel events and stats, generic kernel events, filesystem inode maps, and the beginning of GPU counter events.

**Important Symbols And Configuration**

- Android performance messages include `CpuPerUidData`, `FrameTimelineEvent`, `GraphicsFrameEvent`, `KernelWakelockData`, `NetworkPacketEvent`, `NetworkPacketBundle`, `PackagesList`, `PixelModemEvents`, `ProtoLogMessage`, `ShellTransition`, SurfaceFlinger layer/transaction messages, and `AndroidUserList`.
- `FrameTimelineEvent` uses nested start/end messages and a `oneof event` to model expected/actual display and surface frame slices. Jank classification is represented through bitmask-like `JankType` values plus `PresentType`, `PredictionType`, and `JankSeverityType`.
- SurfaceFlinger schemas are large state models. `LayerProto` captures layer hierarchy, transforms, crops, buffers, regions, blur, shadow, border, corner radii, metadata maps, input info, HWC composition, and trusted overlay state. `TransactionTraceFile`, `TransactionTraceEntry`, `TransactionState`, and `LayerState` encode transaction timelines and change masks.
- Chrome schemas include `ChromeBenchmarkMetadata`, `ChromeMetadataPacket`, `BackgroundTracingMetadata`, `ChromeTraceEvent`, `ChromeEventBundle`, `ChromeTrigger`, and V8 code messages.
- V8 messages are ABI/tooling relevant: `V8JsCode`, `V8InternalCode`, `V8WasmCode`, `V8RegExpCode`, and `V8CodeMove` carry instruction addresses, sizes, machine-code bytes, bytecode bytes, source maps, isolate ids, and code relocation data.
- ETW messages model Windows kernel events: context switches, ready-thread events, memory info, file I/O, disk I/O, stack walks, and an `EtwTraceEvent` `oneof`.
- ftrace is the largest visible area. Individual event messages are grouped by subsystem (`sched`, `block`, `ext4`, `f2fs`, `kmem`, `power`, `binder`, `irq`, `timer`, `kvm`, display/GPU vendor events, etc.). `FtraceEvent` is the central tagged `oneof` mapping event names to numeric field ids.
- `FtraceStats`, `FtraceParseStatus`, `FtraceEventBundle`, and `FtraceClock` are especially important for binary trace ingestion. They record per-CPU buffer state, data loss, parse/ABI errors, clock alignment data, compact sched encoding, and optional raw broken ABI pages.
- Several fields use `[packed = true]` for repeated primitive arrays, and `[jstype = JS_STRING]` for 64-bit values that need safe JavaScript representation.
- Compatibility controls are visible through `reserved` field numbers, `deprecated = true`, comments for removed field ids, and stable numeric enum/field assignments.
- Magic-number wrappers exist for legacy Winscope files: `LayersTraceFileProto` uses `.LYRTRACE` constants and `TransactionTraceFile` uses `.TNXTRACE` constants.

**Dependencies And Cross-References**

- Common geometry/state messages such as `RectProto`, `RegionProto`, `SizeProto`, `TransformProto`, `ColorProto`, `CornerRadiiProto`, `BlurRegion`, `ColorTransformProto`, `BoxShadowSettings`, and `BorderSettings` are reused by ShellTransition, SurfaceFlinger layers, and transactions.
- `NetworkPacketBundle` can inline `NetworkPacketEvent` or reference an interned context by iid; `NetworkPacketContext` stores the internable version.
- `ProtoLogViewerConfig` references `ProtoLogLevel`, which is not defined in this chunk.
- `ClockSnapshot` references `BuiltinClock`, noted as coming from `../common/builtin_clock.proto`, but that definition is not visible here.
- `ExtensionDescriptor` depends on the local descriptor schema: `FileDescriptorSet`, `FileDescriptorProto`, `DescriptorProto`, `FieldDescriptorProto`, and related descriptor messages.
- `FtraceEventBundle` depends on `FtraceEvent`, `FtraceParseStatus`, and `FtraceClock`; `FtraceEvent` depends on hundreds of subsystem event messages defined earlier in the chunk.
- The visible `GpuCounterEvent` is truncated at the end, so only the opening contract and descriptor-mode comment are available.

**Integration Role**

This chunk defines the wire format consumed by Perfetto producers, trace processors, UI tooling, and generated language bindings. The numeric field ids in `oneof` blocks, packed repeated arrays, `reserved` declarations, and legacy magic numbers are part of the trace compatibility boundary. The ftrace and ETW sections bridge raw OS/kernel event streams into typed protobuf records, while Android/Chrome/V8 sections provide higher-level platform and runtime metadata.

**Risks**

- Field ids and enum values are ABI-sensitive. Reusing removed or reserved tags would break backward/forward compatibility.
- Some enum fields are documented as bitmasks even though protobuf enums are scalar, such as `FrameTimelineEvent.JankType`; consumers must treat them accordingly.
- Several 64-bit ids/timestamps use `jstype = JS_STRING`; JavaScript consumers that ignore this can lose precision.
- `oneof` additions in central records like `FtraceEvent` and `EtwTraceEvent` must preserve existing ids and parser expectations.
- ftrace parsing is explicitly sensitive to kernel ring-buffer ABI. The presence of many `FTRACE_STATUS_ABI_*` statuses and `broken_abi_trace_page` shows parser robustness and diagnostics are core concerns.
- The file contains deprecated fields and comments for removed field ids; generated-code users need to tolerate old traces without writing new data into deprecated paths.
- This is a partial chunk, beginning mid-message and ending mid-`GpuCounterEvent`, so package/syntax/import context and surrounding top-level trace packet integration are not visible.

**Study Notes**

Read this as a schema contract, not executable logic. The most important study targets are the central envelope messages: `FrameTimelineEvent`, SurfaceFlinger `LayerProto`/`TransactionState`, `V8*Code`, `EtwTraceEvent`, `FtraceEvent`, `FtraceStats`, and `FtraceEventBundle`. For compiler or binary tooling work, focus on protobuf field numbering, `oneof` dispatch, packed repeated encoding, descriptor messages, raw `bytes` payloads, and the explicit compatibility markers (`reserved`, deprecated fields, removed-id comments, magic numbers).
