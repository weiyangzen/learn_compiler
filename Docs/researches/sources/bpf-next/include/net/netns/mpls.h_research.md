# Research: sources/bpf-next/include/net/netns/mpls.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/mpls.h`
Stores per-netns MPLS settings and the platform-label table, protected by a mutex plus `seqcount_mutex_t` and exposed through a sysctl header. The interesting integration detail is the RCU pointer-to-pointer label table combined with sequence-counted mutation.
