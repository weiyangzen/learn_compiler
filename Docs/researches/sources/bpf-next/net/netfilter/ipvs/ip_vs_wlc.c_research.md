# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_wlc.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_wlc.c`
Implements weighted least connection (`wlc`): choose the backend minimizing `dest_overhead / weight`, with `ip_vs_dest_conn_overhead()` capturing the load numerator. The file is structurally almost identical to `sed` except it does not add the incoming job to the overhead, and it rejects overloaded/quiesced backends. Dependencies are just IPVS destination counters and list traversal. Study note: this is the classic IPVS weighted scheduler baseline against which `sed`, `nq`, `lblc`, and `lblcr` build extra policy.
