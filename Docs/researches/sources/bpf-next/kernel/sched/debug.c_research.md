# Research: sources/bpf-next/kernel/sched/debug.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/debug.c`
- Purpose: scheduler debugfs/procfs support for inspecting and tweaking scheduler features, tunables, domains, runqueues, task stats, and deadline server runtime/period parameters.
- Important symbols: debugfs file ops for `features`, `tunable_scaling`, `preempt`, `verbose`, `debug`; server controls via `sched_server_write_common()` and the fair/ext server runtime/period files; printing helpers like `print_cpu()`, `print_cfs_rq()`, `print_rt_rq()`, `print_dl_rq()`, `proc_sched_show_task()`.
- Dependencies/integration: depends on debugfs, seq_file, scheduler global tunables, sched-domain rebuild/debug hooks, NUMA/cgroup/schedstat conditionals, and directly invokes `dl_server_stop()`, `dl_server_apply_params()`, and `dl_server_start()` when editing server parameters.
- Risks/study notes: this is debug/control-plane code, not hot-path scheduling logic, but it mutates live scheduler state under rq locks and domain locks. Output content is highly config-gated, and some files are intentionally marked unsafe or verbose because they expose live internal scheduler state.
