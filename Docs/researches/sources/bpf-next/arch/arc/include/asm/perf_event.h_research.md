# Research: sources/bpf-next/arch/arc/include/asm/perf_event.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/perf_event.h`
Defines ARC performance-counter register numbers, bitfield layouts for build registers, ARC-specific perf event IDs, and `perf_arch_bpf_user_pt_regs`. Integration role is perf PMU support and eBPF perf register view. Risk: only declaration/constants here; actual PMU implementation must match these encodings.
