# Research: sources/bpf-next/tools/perf/util/bpf_off_cpu.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_off_cpu.c`
- Purpose: perf-side setup for off-CPU analysis using BPF, including both aggregated stats and direct raw sample dumping into a `bpf-output` event.
- Important symbols/config: `MAX_STACKS`, `MAX_PROC`, `OFF_CPU_TIMESTAMP`, `struct off_cpu_key`, `off_cpu_config()`, `off_cpu_start()`, `off_cpu_finish()`, `check_sched_switch_args()`, `off_cpu_write()`.
- Dependencies/integration: requires `off_cpu.bpf.c`, perf hooks (`record_start`/`record_end`), `parse_event()` for synthetic `bpf-output`, CPU/thread/cgroup filters, and sample-format assumptions via `OFFCPU_SAMPLE_TYPES`.
- Risks: global `skel`; `ntasks` sizing logic for `target->pid` looks suspicious (`if (ntasks < MAX_PROC) ntasks = MAX_PROC` forces minimum large map); writing synthetic samples assumes a constrained sample_type layout.
- Study notes: split the feature mentally into live BPF collection and post-run translation of BPF map contents into perf sample records.
