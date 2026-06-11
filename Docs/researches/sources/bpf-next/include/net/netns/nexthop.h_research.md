# Research: sources/bpf-next/include/net/netns/nexthop.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/nexthop.h`
Holds per-netns nexthop objects indexed by RB-tree and device hash, plus an allocation sequence/id counter and blocking notifier chain. The comments indicate `seq` is protected by `rtnl_mutex`, so lock discipline matters if callers extend this state.
