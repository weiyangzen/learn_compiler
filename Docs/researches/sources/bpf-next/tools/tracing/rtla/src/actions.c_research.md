# Research: sources/bpf-next/tools/tracing/rtla/src/actions.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/actions.c`
- Purpose: parses and executes rtla threshold/end actions: save trace, send signal, run shell command, or continue tracing.
- Important symbols/config: dynamic `struct actions` list, `actions_parse()` DSL (`trace`, `signal`, `shell`, `continue`), `actions_perform()` execution loop.
- Dependencies/integration: uses `save_trace_to_file()`, `strtoi()`, `strncmp_static()`, and shared `tracefs_instance` plumbing via `trace_output_inst`.
- Risks/study notes: `ACTION_SHELL` executes arbitrary `system()` commands; `actions_init()` relies on callers providing zeroed storage for `present[]`; `continue` short-circuits action execution by setting `continue_flag` and returning.
