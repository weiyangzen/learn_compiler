# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_sed.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_sed.c`
Implements `sed` (“shortest expected delay”), effectively weighted least-connection with the incoming job counted as `+1` in the cost function. Core logic is `ip_vs_sed_dest_overhead` and `ip_vs_sed_schedule`, which cross-multiply overhead and weight to avoid floating point and skip overloaded/quiesced destinations. Dependencies are only IPVS counters and list traversal. Study note: comparing this with `wlc` and `nq` is useful because the files differ almost entirely in the overhead function and idle-shortcut behavior.
