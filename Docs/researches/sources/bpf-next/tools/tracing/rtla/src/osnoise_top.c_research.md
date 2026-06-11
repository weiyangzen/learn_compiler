# Research: sources/bpf-next/tools/tracing/rtla/src/osnoise_top.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/osnoise_top.c`
- Purpose: “top” view for osnoise/hwnoise, aggregating per-CPU runtime/noise/sample/counter statistics from live tracer events.
- Important symbols/config: `osnoise_top_handler()` for `ftrace:osnoise`, per-CPU `osnoise_top_cpu`, pretty terminal output, HW-noise mode using `MODE_HWNOISE`.
- Dependencies/integration: registered as a `tool_ops` implementation; relies on common loops and osnoise config helpers, and on `tep_register_event_handler()` for event decoding.
- Risks/study notes: CPU availability percentage is computed from accumulated runtime/noise and printed as fixed-point; pretty output depends on TTY detection and terminal-clear escape sequences.
