# Research: sources/bpf-next/include/net/netns/smc.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/smc.h`
Stores per-netns SMC statistics, fallback-reason state, handshake constraint flags, sysctl values, and optional handshake-control BPF state. Integration is mixed mutex/RCU/config-gated storage, with the main risk being feature-dependent semantics rather than data layout complexity.
