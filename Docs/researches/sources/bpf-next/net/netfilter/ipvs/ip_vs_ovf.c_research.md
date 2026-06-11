# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_ovf.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_ovf.c`
Implements `ovf` (“overflow”) scheduling: keep assigning to the highest-weight backend until its active connections exceed its weight, then spill to the next eligible backend. The single function `ip_vs_ovf_schedule` scans for the highest eligible weight while skipping overloaded, quiesced, or already-overflowed backends. It depends only on IPVS destination weights/active connection counters and exposes a very narrow interpretation of load. Main risk is algorithmic: for UDP or protocols where `activeconns` is a weak proxy, this policy can be badly skewed.
