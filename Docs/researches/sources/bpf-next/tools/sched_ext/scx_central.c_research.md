# Research: sources/bpf-next/tools/sched_ext/scx_central.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_central.c`
Userspace loader/monitor for `scx_central`. It opens the skeleton with compat macros, sets `central_cpu`, CPU count, and slice duration, resizes the BPF-side per-CPU arrays, loads/attaches struct_ops, then prints periodic counters from BSS until signaled or the BPF side exits. Integration depends on libbpf, generated skeletons, and the shared UEI/compat headers. Risk: it assumes `libbpf_num_possible_cpus()` is the right sizing input for all arrays and only warns, rather than adapting, when timer pinning is unavailable.
