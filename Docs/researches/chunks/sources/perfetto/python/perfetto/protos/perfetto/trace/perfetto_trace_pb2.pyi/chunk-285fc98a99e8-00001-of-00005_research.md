## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

Partial Python type stub for Perfetto trace protobuf bindings. This chunk defines exported enum wrappers, module-level enum constants, and many `_message.Message` subclasses that describe Perfetto tracing configuration and descriptor schemas. It is generated-style `.pyi` surface, not runtime implementation.

Purpose:
- Provides static typing for generated protobuf module `perfetto_trace_pb2`.
- Models Perfetto trace configuration objects such as `TraceConfig`, `DataSourceConfig`, `FtraceConfig`, `PerfEventConfig`, `HeapprofdConfig`, `SysStatsConfig`, and many Android/Chrome/GPU tracing configs.
- Exposes large enum vocabularies for Android stats atoms, ftrace parse status/clock values, clocks, log levels, GPU units/groups, perf counters, buffer policies, and tracing modes.

Important symbols:
- Global `DESCRIPTOR: _descriptor.FileDescriptor` is the protobuf file descriptor entry point.
- Enum wrappers inherit from `int` with `_enum_type_wrapper.EnumTypeWrapper`, matching protobuf Python enum behavior.
- `AtomId` is very large and maps Android statsd atom names into typed constants.
- `MeminfoCounters` and `VmstatCounters` enumerate Linux memory/vmstat counters used by `SysStatsConfig`.
- `DataSourceDescriptor` describes producer-advertised data source capabilities, including `VmProgram`, GPU counter, track event, and ftrace descriptors.
- `DataSourceConfig` is the main per-source config union-like message. Visible fields cover ftrace, process stats, sys stats, heapprofd, Java hprof, Android power/log, GPU, perf events, Chrome/V8, ETW, QNX, journald, and test configs.
- `TraceConfig` begins the top-level trace session config, with visible fields for buffers, data sources, duration, guardrails, output file behavior, triggers, compression, UUIDs, filters, priority, flush behavior, multi-machine tracing, and notes.
- `TraceConfig.BufferConfig` starts near the end of the chunk and defines buffer sizing/fill behavior plus experimental buffer modes.

Dependencies:
- Depends on `google.protobuf` internals: `containers`, `enum_type_wrapper`, `python_message`, `descriptor`, and `message`.
- Uses `collections.abc.Iterable`/`Mapping` and typing helpers for constructor type signatures.
- Message fields use protobuf container types such as `RepeatedScalarFieldContainer` and `RepeatedCompositeFieldContainer`.

Integration role:
- This file is the typed Python API boundary for Perfetto protobuf users. Python code can construct configs like `TraceConfig(data_sources=[...])`, `FtraceConfig(ftrace_events=[...])`, or `PerfEventConfig(timebase=...)` with type checker support.
- Nested message classes mirror protobuf nesting, so callers must use qualified symbols such as `FtraceConfig.KprobeEvent`, `PerfEvents.Timebase`, or `GpuCounterConfig.InstrumentedSamplingConfig.ActivityNameFilter`.
- Field number constants preserve protobuf wire-schema identity for generated message reflection and compatibility checks.

Risks:
- This is a generated stub: manual edits would likely be overwritten and could desynchronize static types from runtime `perfetto_trace_pb2.py`.
- The file relies on protobuf internal modules, so protobuf package version changes can affect typing/runtime expectations.
- Several configs expose high-impact tracing options: ftrace/kprobe/function graph settings, perf raw events, heap profiling, process scanning, system logs, packet tracing, and guardrail controls. Incorrect configs can increase overhead, collect sensitive data, or fail on unsupported platforms.
- The chunk is incomplete; `TraceConfig.BufferConfig.__init__` is cut off, and later message definitions may add important top-level trace fields or packet payload schemas not visible here.

Study notes:
- Treat this as schema surface, not business logic. The key learning path is understanding how `TraceConfig` contains repeated `DataSourceConfig`, and each data source selects one specialized config message.
- Pay attention to enum defaults ending in `UNSPECIFIED`/`UNKNOWN`; generated protobuf code often maps absent enum fields to zero-valued defaults.
- Repeated fields are protobuf containers, not plain lists after construction.
- Constructor signatures accept either message instances or mappings for composite fields, which is useful for ergonomic config construction but can hide schema mistakes until protobuf validation/serialization.
