# Research: sources/bpf-next/tools/sched_ext/scx_simple.bpf.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_simple.bpf.c`
- Purpose: minimal example sched_ext BPF scheduler supporting global FIFO or weighted vtime scheduling.
- Important symbols: `fifo_sched` rodata knob, `vtime_now`, percpu `stats` map with `[local, global]`, callbacks `simple_select_cpu`, `simple_enqueue`, `simple_running`, `simple_stopping`, `simple_enable`, `simple_init`.
- Dependencies: `scx/common.bpf.h`, sched_ext DSQ helpers, UEI macros.
- Integration role: baseline/example scheduler; compared to `scx_sdt`, it uses map-based counters and simpler queueing semantics.
- Risks: `vtime_now` update is explicitly racy across CPUs; fairness behavior depends on shared DSQ and no explicit preemption logic.
- Study notes: shows two enqueue modes: direct local dispatch on idle target CPU, otherwise global DSQ insertion with optional vtime ordering.
