# Research: sources/bpf-next/include/net/netns/sctp.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/sctp.h`
Defines the very large per-netns SCTP state block: stats, proc/sysctl entries, control/tunnel sockets, address lists and timers, locking, and many protocol tunables documented inline. The main study value is in those comments because they encode protocol meaning; risks come from many mutable lists with separate locks and the large number of per-net behavioral switches.
