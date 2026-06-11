# Research: sources/bpf-next/drivers/input/keyboard/applespi_trace.h

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/applespi_trace.h`
- Purpose: defines applespi tracepoints for packet/message dumps and IRQ observation.
- Important symbols/config: `DECLARE_EVENT_CLASS(dump_message_template)` captures event type, packet type, and raw buffer bytes; `DEFINE_DUMP_MESSAGE_EVENT(...)` instantiates command/data/CRC tracepoints; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` wire the generated trace source.
- Dependencies/integration: depends on Linux tracepoint infrastructure and `applespi.h`; `CREATE_TRACE_POINTS` in `applespi.c` materializes the trace definitions.
- Risks: trace payloads copy raw packet buffers, so enabling tracing on busy hardware can be high-volume; consumers must interpret buffers using the protocol structs in `applespi.c`.
- Study notes: this file is purely instrumentation; runtime behavior is unchanged unless tracepoints are enabled.
