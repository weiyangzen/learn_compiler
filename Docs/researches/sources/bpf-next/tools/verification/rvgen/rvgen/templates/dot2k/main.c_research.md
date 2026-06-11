# Research: sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/main.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/main.c`
Template for generated runtime-verification monitors with tracepoint instrumentation. The generated/self-contained logic is separated from the manual instrumentation area through placeholders like `%%TRACEPOINT_HANDLERS_SKEL%%`, `%%TRACEPOINT_ATTACH%%`, and `%%TRACEPOINT_DETACH%%`; it also wires in `da_monitor_init()`/`da_monitor_destroy()`. Risks are the intentionally incomplete placeholders and the need to correctly map kernel events to model events.
