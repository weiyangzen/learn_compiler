# Research: sources/bpf-next/tools/perf/util/bpf_kwork_top.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_kwork_top.c`
- Purpose: perf-side BPF implementation of `kwork top`, aggregating runtime per work/task and CPU.
- Important symbols/config: local wire structs (`time_data`, `work_data`, `task_data`, `work_key`, `task_key`) must stay in sync with the BPF file; per-class autoload picks IRQ, softirq, sched.
- Dependencies/integration: uses `kwork_top.bpf.c`, `perf_kwork->add_work`, optional CPU filtering, and task metadata lookup from `kwork_top_tasks`.
- Risks: global skeleton; `perf_kwork__top_read_bpf()` leaks `data` on some early-return error paths; task name is strdup'd without explicit ownership shown here.
- Study notes: unlike `bpf_kwork.c`, this aggregates top consumers rather than summary counts/maxima.
