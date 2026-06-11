# Research: sources/bpf-next/kernel/cgroup/rstat.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/rstat.c`
- Purpose: generic recursive statistics (“rstat”) infrastructure for cgroup base stats and subsystem-specific flush callbacks, with BPF integration points.
- Important symbols/configuration: locks `rstat_base_lock` and per-subsystem `rstat_ss_lock`; per-cpu lockless backlog lists; update API `css_rstat_updated()`, flush API `css_rstat_flush()`, initialization `css_rstat_init()/exit()` and `ss_rstat_init()`, tree-build helpers `css_process_update_tree()` / `css_rstat_updated_list()`, weak BPF hook `bpf_rstat_flush()`, BTF kfunc registration, base-stat accounting helpers and `cgroup_base_stat_cputime_show()`.
- Dependencies: cgroup core CSS topology, per-cpu allocators, llist, u64_stats synchronization, scheduler CPU time accounting, BPF/BTF registration, tracepoints.
- Integration role: subsystem stats mark per-cpu updates locklessly, then flushers aggregate and propagate subtree deltas; base cgroup CPU stats are implemented on top of this mechanism.
- Risks: concurrency model is subtle: lockless per-cpu enqueue, per-subsystem flush locks, self-terminated child lists, and explicit NMI caveats for architectures lacking safe cmpxchg/percpu ops; ordering guarantees are intentionally minimal beyond child-before-parent.
- Study notes: `css_uses_rstat()` gates participation; root cgroup CPU time is synthesized directly from global cpustats instead of flushed from ancestors; BPF programs can call the exported kfuncs.
