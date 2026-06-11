# Research: sources/bpf-next/tools/perf/util/bpf_skel/off_cpu.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/off_cpu.bpf.c`
- Purpose: BPF-side off-CPU tracker that records schedule-out timestamps/stacks and either dumps direct perf samples above a threshold or aggregates shorter delays in a hash map.
- Important symbols/config: stack trace map `stacks`, perf output `offcpu_output`, task-storage `tstamp`, aggregate map `off_cpu`, filter maps, rodata flags (`has_cpu`, `has_task`, `has_cgroup`, `uses_tgid`, `has_prev_state`, `needs_cgroup`, `uses_cgroup_v1`), `offcpu_thresh_ns`.
- Dependencies/integration: driven by `bpf_off_cpu.c`; attached to `tp_btf/sched_switch` and `task_newtask`.
- Risks: stack capture stores both stack ID and full stack copy, increasing memory pressure; filter inheritance for TGID mode depends on `task_newtask`; only interruptible/uninterruptible sleep states are counted.
- Study notes: the direct sample-dump path and aggregate-hash path are mutually chosen by threshold.
