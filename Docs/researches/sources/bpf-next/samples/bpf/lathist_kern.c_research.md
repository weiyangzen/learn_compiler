# Research: sources/bpf-next/samples/bpf/lathist_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/lathist_kern.c`
Two kprobe-based BPF programs measure time between `trace_preempt_off` and `trace_preempt_on`, bucketed logarithmically into `my_lat`; `my_map` stores per-CPU start timestamps. Important configuration is `MAX_CPU=4`, `MAX_ENTRIES=20`, and the local `log2`/`log2l` helpers. Dependencies are kprobe hook availability and BPF array maps. Risk is platform fit: CPU count is hard-coded, and the approach assumes those internal trace functions exist and are probeable.
