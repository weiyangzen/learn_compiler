# Research: sources/bpf-next/include/net/netns/mctp.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/mctp.h`
Defines per-netns MCTP route lists, bound-socket hash tables, tag/key allocation state, default network id, and neighbor list storage. The `mctp_bind_hash()` helper shows how `(type, src_eid, dest_eid)` drives lookup; concurrency is split across RTNL, mutexes, spinlocks, and RCU, so lifetime rules matter more than the storage itself.
