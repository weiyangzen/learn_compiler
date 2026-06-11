# Research: sources/bpf-next/drivers/net/hyperv/Makefile

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/hyperv/Makefile`
- Purpose: build recipe for the Hyper-V network driver objects.
- Important symbols/config: `obj-$(CONFIG_HYPERV_NET) += hv_netvsc.o`; composite object members are `netvsc_drv.o`, `netvsc.o`, `rndis_filter.o`, `netvsc_trace.o`, and `netvsc_bpf.o`.
- Dependencies/integration: shows that `netvsc.c` is only one layer; datapath, control plane, tracing, and BPF/XDP support are split across multiple objects and linked into `hv_netvsc`.
- Risks/study notes: useful for scoping code reading. Any behavior around ndo wiring, RNDIS negotiation, or tracepoints may live outside the visible subset.
