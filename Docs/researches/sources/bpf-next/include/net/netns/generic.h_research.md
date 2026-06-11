# Research: sources/bpf-next/include/net/netns/generic.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/generic.h`
Provides the generic per-netns private-data access model and the `net_generic()` helper that RCU-dereferences `net->gen` and returns the module-owned slot by id. The comments are the main contract: modules own allocation via pernet ops and must not retarget these pointers during a namespace lifetime.
