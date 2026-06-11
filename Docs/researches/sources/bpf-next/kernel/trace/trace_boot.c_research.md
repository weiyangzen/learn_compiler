# Research: sources/bpf-next/kernel/trace/trace_boot.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_boot.c`
- Purpose: applies boot-time tracing configuration from bootconfig/XBC nodes under `ftrace`, including instance options, tracer selection, event enablement, dynamic kprobe/synthetic events, hist triggers, buffer sizing, and CPU masks.
- Important symbols/configuration: `trace_boot_set_instance_options()`, `trace_boot_enable_events()`, `trace_boot_init_events()`, `trace_boot_enable_tracer()`, and `trace_boot_init()` are the main flow. Histogram command composition is built by `trace_boot_compose_hist_cmd()` and helpers such as `trace_boot_hist_add_array()` and `trace_boot_hist_add_handlers()`.
- Dependencies: bootconfig/XBC APIs, trace core APIs from `trace.h`, event filtering/trigger APIs, dynamic event command helpers (`kprobe_event_*`, `synth_event_*`), cpumask parsing, buffer resizing, tracer selection, and `disable_tracing_selftest()`. Several features are compile-time gated by `CONFIG_EVENT_TRACING`, `CONFIG_KPROBE_EVENTS`, `CONFIG_SYNTH_EVENTS`, `CONFIG_HIST_TRIGGERS`, and `CONFIG_DYNAMIC_FTRACE`.
- Integration role: this is the boot-time control-plane bridge from bootconfig syntax into live tracing instances. It configures the global trace array and any named instances before normal runtime tracefs interaction.
- Risks and study notes: command buffers are capped at `MAX_BUF_LEN` 256, so long event names, filters, or histogram expressions are truncated/rejected. Histogram composition strips spaces from variable expressions and only partially propagates `append_printf()` overflow errors until the final end-of-buffer check. Read-only trace arrays reject tracer/buffer changes. The code depends on external helpers not shown here such as `trace_array_get_by_name()` and `trace_array_set_clr_event()`.
