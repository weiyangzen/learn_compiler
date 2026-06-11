# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_cpu.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cpu.h`
Purpose: match payload for CPU-local packet selection. Important symbol: `xt_cpu_info { cpu, invert; }`. Integration role: matches packets handled on a given CPU, useful with RPS/RFS or queue pinning; risks/study notes: semantics depend on runtime CPU mapping, not stable flow identity.
