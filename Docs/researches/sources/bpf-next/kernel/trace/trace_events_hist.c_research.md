# Research: sources/bpf-next/kernel/trace/trace_events_hist.c

Source group: `group-003949-74a0fde7a3d6`
Grouped report: `Docs/researches/groups/group-003949-74a0fde7a3d6_research.md`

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
