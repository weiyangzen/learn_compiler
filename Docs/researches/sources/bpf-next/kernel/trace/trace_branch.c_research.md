# Research: sources/bpf-next/kernel/trace/trace_branch.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_branch.c`
- Purpose: implements the branch tracer and branch statistics views for likely/unlikely annotations and optional all-branches profiling.
- Important symbols/configuration: runtime tracer state is `branch_tracer` plus `branch_tracing_enabled`; `probe_likely_condition()` logs `TRACE_BRANCH` entries; `enable_branch_tracing()` / `disable_branch_tracing()` toggle capture; `ftrace_likely_update()` is the exported instrumentation hook that updates counters and optionally logs a trace event. Stats readers are built around linker sections `__start_annotated_branch_profile` / `__stop_annotated_branch_profile` and optionally `__start_branch_profile`.
- Dependencies: trace core (`trace.h`, `trace_output.h`, `trace_stat.h`), ring buffer reservation/commit, ftrace likely-data structures, seq_file, and branch-profile linker-generated arrays. Core functionality is compiled only with `CONFIG_BRANCH_TRACER`; broader stats depend on `CONFIG_PROFILE_ALL_BRANCHES`.
- Integration role: serves two audiences: live tracing output through the `branch` tracer/event, and summarized statistics through stat tracer registrations (`branch_annotated`, `branch_all`). The emitted record layout comes from `trace_entries.h`.
- Risks and study notes: `ftrace_likely_update()` explicitly notes its counter updates are not atomic. Logging uses a manual recursion bit (`TRACE_BRANCH_BIT`) and IRQ disable to avoid reentry. Only one `branch_tracer` instance is active globally. `init_branch_tracer()` treats a falsey `register_trace_event()` result as failure, so the return convention of that helper is important.
