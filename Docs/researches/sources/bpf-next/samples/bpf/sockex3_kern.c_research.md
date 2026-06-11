# Research: sources/bpf-next/samples/bpf/sockex3_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sockex3_kern.c`
Tail-call based packet parser sample: `main_prog` dispatches by ethertype into a `PROG_ARRAY`, with separate programs for VLAN, MPLS, IPv4, and IPv6, accumulating stats per full `flow_key_record`. Important symbols are `prog_array_init`, the per-CPU scratch `percpu_map`, `parse_eth_proto`, and `update_stats`. Dependencies are BPF tail calls, packet CB scratch space (`skb->cb[0]`), and legacy load helpers. Study note: this shows decomposition of a complex parser across multiple BPF programs; risks are tail-call limits and manual scratch-state discipline.
