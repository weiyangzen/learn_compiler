# Research: sources/bpf-next/include/net/netns/can.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/can.h`
Defines per-netns CAN state including procfs entries, receive filter lists, stats timer data, and the CAN gateway job list. Integration is with CAN receive-path filtering and proc/sysctl exposure; the main study point is that this type only stores state, while locking and timer ownership semantics are external.
