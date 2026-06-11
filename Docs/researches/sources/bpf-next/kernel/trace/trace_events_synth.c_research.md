# Research: sources/bpf-next/kernel/trace/trace_events_synth.c

Source group: `group-003949-74a0fde7a3d6`
Grouped report: `Docs/researches/groups/group-003949-74a0fde7a3d6_research.md`

## `sources/bpf-next/kernel/trace/trace_events_synth.c`
Purpose: implements synthetic trace events as dynamic events: command parsing/registration, field-schema definition, print formatting, and runtime emission APIs for kernel code and histogram-trigger actions.

Important symbols/configuration:
- Error/reporting: local `ERRORS`, `synth_err()`, `last_cmd`.
- Dynamic-event registration: `struct dyn_event_operations synth_event_ops`, `trace_events_synth_init_early()`, `trace_events_synth_init()`.
- Core types/helpers: `struct synth_trace_event`, `struct synth_event`, `struct synth_field`, `find_synth_event()`.
- Field/type processing: `parse_synth_field()`, `synth_field_size()`, `synth_field_fmt()`, `synth_field_is_string()`, `synth_field_is_stack()`.
- Tracepoint/call registration: `register_synth_event()`, `unregister_synth_event()`, `synth_event_define_fields()`, `set_synth_event_print_fmt()`.
- Runtime emission: `trace_event_raw_event_synth()` for hist-trigger probes, plus exported APIs `synth_event_trace()`, `synth_event_trace_array()`, `synth_event_trace_start()`, `synth_event_add_next_val()`, `synth_event_add_val()`, `synth_event_trace_end()`.
- Command-builder/exported helpers: `synth_event_cmd_init()`, `synth_event_add_field*()`, `synth_event_gen_cmd_array_start()`, `synth_event_create()`, `synth_event_delete()`.

Dependencies:
- Integrates with dynamic event infrastructure, trace event registration, tracepoints, tracefs, module refs, and trace probe helpers (`trace_probe.h`, `trace_probe_kernel.h`).
- Uses `trace_synth.h` as its visible subsystem interface.
- Connected directly to histogram actions: hist code looks up `struct synth_event` and feeds `var_ref_vals` into `trace_event_raw_event_synth()`.

Integration role:
- Provides the schema and runtime for “synthetic” events that are not backed by a native kernel instrumentation site.
- Serves as the target for histogram `onmatch`/`trace` actions and also as a general kernel API for emitting structured trace events.
- Bridges command-based userspace creation (`synthetic_events` tracefs file) and in-kernel programmatic creation/emission.

Risks:
- Field syntax compatibility is intentionally versioned but `check_field_version()` currently always returns `1`; future extensions must preserve old command semantics carefully.
- Dynamic strings and stack traces use `__data_loc`-style packing; offset/length correctness is critical.
- Event lifetime rules are strict: synthetic events cannot be deleted while referenced by hist triggers or active tracing users (`ref`, `trace_event_dyn_busy()`).
- Piecewise trace API disallows dynamic fields and forbids mixing positional and named setters; misuse returns errors but is easy to get wrong from callers.
- `synth_event_reg()` wraps module refcounting around generic event registration; incorrect unregister balance would be costly.

Study notes:
- Split reading into three layers: command parsing/creation, event registration/format definition, and runtime write paths.
- `trace_event_raw_event_synth()` is the key bridge from histogram variables to emitted synthetic events.
- Compare `synth_event_trace()` vs `synth_event_trace_start()/add*/end()` to understand supported producer patterns and their limitations.
