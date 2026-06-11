# Research: sources/bpf-next/tools/sched_ext/scx_simple.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_simple.c`
- Purpose: userspace loader and stat reader for `simple_ops`.
- Important symbols: `read_stats()` folds percpu array counters into totals; `-f` flips `skel->rodata->fifo_sched`.
- Dependencies: libbpf, `scx/common.h`, generated `scx_simple.bpf.skel.h`.
- Integration role: attaches the simple scheduler and prints local/global queue counts once per second.
- Risks: `read_stats()` assumes exactly two map entries and successful `libbpf_num_possible_cpus()`; minimal error reporting.
- Study notes: demonstrates the older pattern of userspace-side percpu map aggregation instead of BSS globals.
