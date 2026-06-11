## `sources/bpf-next/kernel/trace/trace_events_hist.c`
Purpose: implements `hist` trace-event triggers, including parsing trigger syntax, building per-event histogram schemas, maintaining `tracing_map` state, resolving inter-trigger variables, and executing actions such as synthetic event emission, `save()`, and conditional snapshotting.

Important symbols/configuration:
- Error/reporting tables: `ERRORS`, `err_text[]`, `last_cmd`, `hist_err()`, `hist_err_clear()`.
- Core data structures: `struct hist_field`, `struct hist_var`, `struct hist_trigger_attrs`, `struct hist_trigger_data`, `struct action_data`, `struct field_var`, `struct hist_elt_data`, `struct track_data`.
- Execution dispatch: `enum hist_field_fn`, `hist_fn_call()`, many `hist_field_*()` evaluators for scalars, strings, timestamps, arithmetic, stack, CPU, comm, execname.
- Parsing/building: `parse_hist_trigger_attrs()`, `parse_assignment()`, `parse_expr()/parse_atom()/parse_field()/parse_var_ref()`, `create_hist_fields()`, `create_sort_keys()`, `parse_actions()/create_actions()`.
- Runtime path: `event_hist_trigger()`, `resolve_var_refs()`, `hist_trigger_elt_update()`, `hist_trigger_actions()`.
- Registration/IO: `event_hist_trigger_parse()`, `hist_register_trigger()`, `hist_unregister_trigger()`, `event_hist_fops`, optional `event_hist_debug_fops`.
- Config gates: `CONFIG_TRACER_SNAPSHOT` for snapshot actions, `CONFIG_HIST_TRIGGERS_DEBUG` for debug dumping.

Dependencies:
- Heavy use of tracing core types/APIs: `trace_event_file`, `event_trigger_data`, `tracing_map`, `tracefs`, named triggers, ring buffer APIs, dynamic synthetic event lookup via `find_synth_event()`.
- Includes local integration points `tracing_map.h` and `trace_synth.h`.
- Uses global synchronization like `event_mutex`, RCU list traversal, and per-CPU scratch storage via `hist_pads`.

Integration role:
- This is the orchestration layer between raw trace events and higher-level aggregation/action behavior.
- It consumes event fields, converts them into histogram keys/values/variables, persists aggregates in `tracing_map`, and can feed synthetic events via `trace_synth()`.
- It also exposes histogram state to userspace through tracefs file operations and poll support.

Risks:
- Parsing is intricate and stateful; expression/variable/action interactions are a likely maintenance hotspot.
- Several string-building paths use fixed-size buffers (`MAX_FILTER_STR_VAL`, local static buffers in `hist_field_name()`), so truncation/format edge cases matter.
- Lifetime/refcounting is nontrivial: hist fields, var refs, named triggers, synthetic event refs, per-CPU pads, and snapshot state all have separate ownership rules.
- `hist_field_name()` uses a static buffer for qualified names, which is simple but not obviously reentrant.
- Arithmetic semantics are specialized: division by zero returns `-1`, constant division may use approximation via `HIST_DIV_SHIFT`, and only limited expression depth is supported.

Study notes:
- Read in phases: trigger-string parsing -> hist-field construction -> tracing-map layout -> runtime event path -> action system.
- Track the distinction between values, keys, vars, var refs, field vars, and save vars; most complexity comes from those categories crossing trigger boundaries.
- `event_hist_trigger_parse()` is the main entry point; `event_hist_trigger()` is the main hot path.

## `sources/bpf-next/kernel/trace/trace_events_inject.c`
Purpose: provides a tracefs write path that lets users inject arbitrary trace event instances by specifying field assignments as text, then serializing them into an event payload and committing them to the trace buffer.

Important symbols/configuration:
- Buffer commit path: `trace_inject_entry()`.
- Text parsing: `parse_field()` parses `field=value` or `field="string"` pairs and resolves `ftrace_event_field`.
- Entry layout helpers: `trace_get_entry_size()`, `trace_alloc_entry()`, `parse_entry()`.
- User-facing file ops: `event_inject_write()`, `event_inject_read()`, `event_inject_fops`.
- Special handling marker: `INJECT_STRING` for pointer-string fields that cannot be meaningfully injected as inline storage.

Dependencies:
- Depends on tracing core metadata and event-field descriptors from `trace.h`.
- Uses `trace_find_event_field()`, `trace_get_fields()`, `tracing_generic_entry_update()`, and trace-event buffer reserve/commit APIs.
- Protected by `event_mutex` when resolving the target `trace_event_file`.

Integration role:
- Acts as a userspace-to-ring-buffer bridge for existing trace event definitions.
- Reuses the event’s field metadata to construct a raw record matching that event’s ABI/layout, including dynamic-string encodings for `FILTER_DYN_STRING` and `FILTER_RDYN_STRING`.

Risks:
- Parser is intentionally limited: only simple numeric literals and quoted strings; malformed spacing/quoting returns errors.
- It rejects function fields and forbids numeric writes into string fields, but relies on field metadata correctness for layout safety.
- Dynamic strings cause `krealloc()` growth while parsing; failure paths are straightforward but easy to audit for partial updates.
- Pointer-string fields are replaced with a constant placeholder rather than a real pointed-to buffer, so behavior is intentionally lossy for those field types.
- No read support; interface is write-only by design (`event_inject_read()` returns `-EPERM`).

Study notes:
- The main mental model is “parse textual assignments into the event’s native binary layout”.
- `parse_entry()` is the central function; inspect how it branches across static strings, dynamic strings, relative dynamic strings, pointer strings, and fixed-size numeric fields.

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
