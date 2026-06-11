# Research: sources/bpf-next/include/linux/trace_events.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/trace_events.h`
- Purpose: central internal API for trace events, event files, dynamic events, formatting helpers, trigger logic, and BPF/perf integration.
- Important symbols/configuration: `struct trace_entry`, `trace_iterator`, `trace_event`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_buffer`, `dynevent_cmd`, and synth/kprobe event helpers. Numerous config gates: `CONFIG_PERF_EVENTS`, `CONFIG_DYNAMIC_EVENTS`, `CONFIG_BPF_EVENTS`, `CONFIG_HIST_TRIGGERS`.
- Dependencies: ring buffer, `trace_seq`, tracepoints, perf, BPF, percpu, IRQ state, eventfs-visible event file concepts.
- Integration role: this is the glue between raw tracepoints, event class metadata, ring-buffer reservation/commit, text formatting, filters/triggers, perf delivery, and BPF programs attached to trace events.
- Risks: extensive lifetime and refcount complexity (`module` vs dynamic refcount, RCU-visible `prog_array`, event file flags); many inline fast paths assume concurrent flag reads are “good enough”; custom/dynamic event APIs are string-command based and easy to misuse.
- Study notes: focus first on `trace_event_call` and `trace_event_file`; `trace_trigger_soft_disabled()` is a good example of fast-path flag screening before heavier trigger/filter work; BPF attachment helpers are fully stubbed out when disabled.
