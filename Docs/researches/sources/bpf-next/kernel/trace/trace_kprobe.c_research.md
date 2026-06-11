# Research: sources/bpf-next/kernel/trace/trace_kprobe.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_kprobe.c`
Purpose: implements dynamic kprobe/kretprobe trace events, including command parsing, registration, enable/disable, tracefs interfaces, perf/BPF integration, boot-time setup, and self-test plumbing.

Important symbols/configuration: `struct trace_kprobe`, `trace_kprobe_ops` for dynevents, `alloc_trace_kprobe()`, `register_trace_kprobe()`, `unregister_trace_kprobe()`, `trace_kprobe_create_internal()`, dispatcher callbacks `kprobe_dispatcher()` / `kretprobe_dispatcher()`, and tracefs ops for `kprobe_events` and `kprobe_profile`. Key config gates include `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_PERF_EVENTS`, and `CONFIG_FTRACE_STARTUP_TEST`.

Dependencies: dynevent layer, trace-probe helpers/templates, kprobes/kretprobes, kallsyms, module notifier APIs, security lockdown checks, perf event hooks, BPF callback paths, and trace event registration/output machinery.

Integration role: turns user/kernel commands like `p:...` and `r:...` into trace events under system `kprobes`, exposes profile/hit counters, supports boot-time `kprobe_event=` definitions, re-registers probes when modules load, and exposes helper APIs such as `kprobe_event_cmd_init()`, `kprobe_event_delete()`, and `create_local_trace_kprobe()`.

Risks: command parsing is complex and error-prone by design, especially symbol-plus-offset, `%return`, maxactive, meta-arg expansion, and duplicate/sibling probe merging. Registration has many failure modes (`-ENOENT`, non-unique symbols, notrace functions, lockdown, enabled-event removal). Return probes must handle the race where `get_kretprobe(ri)` becomes `NULL`.

Study notes: `validate_probe_symbol()` and `number_of_same_symbols()` are the key ambiguity checks; `append_trace_kprobe()` merges multiple physical probes into one logical event only when arg layouts match; trace/perf delivery is controlled by `TP_FLAG_TRACE` / `TP_FLAG_PROFILE`; boot events are created at early init, then enabled by matching `trace_event_file` entries.
