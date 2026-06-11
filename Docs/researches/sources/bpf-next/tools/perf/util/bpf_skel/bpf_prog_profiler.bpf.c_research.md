# Research: sources/bpf-next/tools/perf/util/bpf_skel/bpf_prog_profiler.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bpf_prog_profiler.bpf.c`
- Purpose: BPF-side profiler that measures perf-counter deltas around execution of a target BPF program via `fentry`/`fexit`.
- Important symbols/config: maps `events`, `fentry_readings`, `accum_readings`; rodata `num_cpu`; programs `fentry_XXX`, `fexit_XXX`, helper `fexit_update_maps()`.
- Dependencies/integration: loaded and retargeted from `bpf_counter.c` using the target program's BTF function name.
- Risks: only counts if `before->counter` is nonzero, so first sample is skipped by design; assumes target program supports BTF-based attach.
- Study notes: user-space installs perf-event FDs per CPU into `events`; BPF side only does local delta accumulation.
