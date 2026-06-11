# Research: sources/bpf-next/include/net/netns/conntrack.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/conntrack.h`
Collects per-netns conntrack protocol timeouts, sysctl knobs, stats, and notifier pointers, with config-gated protocol-specific substructures and flow-offload timeout knobs. Its integration role is central storage for conntrack behavior, and the main risk is assuming fields always exist since the struct shape depends heavily on protocol and feature configs.
