# Research: sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.bpf.c`
- Purpose: BPF collector for syscall counts/errors/latency, aggregated by thread, CPU, or cgroup.
- Important symbols/config: maps `syscall_trace_map` and `syscall_stats_map`; globals `enabled`, `aggr_mode`, `use_cgroup_v2`, `perf_subsys_id`; programs `sys_enter`, `sys_exit`, `process_exit`.
- Dependencies/integration: depends on `syscall_summary.h`; uses raw BTF `sys_enter/sys_exit` and `sched_process_exit`.
- Risks: unmatched enter/exit pairs are handled only by `process_exit`; per-tid state stored in a hash may be lost under pressure; cgroup-v1 lookup depends on subsystem enum stability/CO-RE.
- Study notes: `process_exit` calling `do_exit(0)` is a cleanup path for threads that terminate mid-syscall.
