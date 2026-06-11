# Research: sources/bpf-next/include/net/netns/bpf.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/bpf.h`
Holds per-network-namespace BPF attachment state: compiled run arrays, directly attached programs, and link lists indexed by `enum netns_bpf_attach_type`. The design is simple but index-coupled, so enum growth must stay synchronized with the fixed-size arrays.
