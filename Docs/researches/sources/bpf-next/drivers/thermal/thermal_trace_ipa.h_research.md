# Research: sources/bpf-next/drivers/thermal/thermal_trace_ipa.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/thermal_trace_ipa.h`
- Purpose: defines three ftrace tracepoints for the thermal power allocator path: `thermal_power_allocator`, per-actor `thermal_power_actor`, and PID-term reporting `thermal_power_allocator_pid`.
- Important symbols: `TRACE_SYSTEM thermal_power_allocator`; each `TRACE_EVENT` captures a `thermal_zone_device *tz` plus allocator state such as requested/granted power, temperature deltas, and PID components.
- Dependencies: `<linux/tracepoint.h>`, local `thermal_core.h`, and `define_trace.h`; relies on `tz->id` and kernel tracepoint infrastructure.
- Integration role: instrumentation-only header included by the thermal IPA implementation so runtime allocator behavior can be observed without affecting control logic.
- Risks: `num_actors` is declared as `int` in `TP_PROTO` but stored as `size_t` in the trace entry; `TP_printk()` for `thermal_power_allocator` omits `num_actors`, so one captured field is not emitted in text output.
- Study notes: this is trace ABI surface for tooling/scripts; `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE thermal_trace_ipa` are required for generated trace code.
