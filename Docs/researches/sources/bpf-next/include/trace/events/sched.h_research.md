# Research: sources/bpf-next/include/trace/events/sched.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sched.h`
- Purpose: central scheduler tracepoint header covering kthread lifecycle, wakeups, context switches, migrations, process fork/exec/exit/wait, schedstats, NUMA balancing, and internal non-tracefs hooks.
- Important symbols/configuration: `sched_wakeup_template`, `sched_process_template`, and schedstat event classes reduce duplication; `__trace_sched_switch_state()` normalizes task state for `sched_switch`; `CONFIG_SCHEDSTATS`, `CONFIG_DETECT_HUNG_TASK`, and `CONFIG_NUMA_BALANCING` gate major chunks of instrumentation.
- Dependencies/integration/risk/study notes: depends on `task_struct`, NUMA helpers, `linux_binprm`, and scheduler internals; integrates both user-visible `TRACE_EVENT`s and internal `DECLARE_TRACE*` hooks for testing/debugging only. Study the distinction between `sched_waking` and `sched_wakeup`, and note that several comments explicitly call out incomplete SCHED_DEADLINE coverage.
