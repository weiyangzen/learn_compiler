# Research: sources/bpf-next/tools/bpf/bpftool/skeleton/profiler.bpf.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/skeleton/profiler.bpf.c`
- Purpose: fentry/fexit profiler program that samples perf-event counters around target BPF program execution and accumulates per-metric deltas.
- Important symbols: maps `events`, `fentry_readings`, `accum_readings`, `counts`; rodata `num_cpu`, `num_metric`; `BPF_PROG(fentry_XXX)` and `BPF_PROG(fexit_XXX)`.
- Dependencies/integration: paired with `profiler.skel.h` in `prog.c` profile mode. Userspace resizes maps, sets attach target, opens perf events, then reads accumulated per-CPU results back from maps.
- Risks/study notes: fixed `MAX_NUM_METRICS=4` matches userspace cap; key math for perf-event array indexing is easy to get wrong. The design samples “before” and “after” values and accumulates only if an fentry reading exists, which is important for interpreting counts.
