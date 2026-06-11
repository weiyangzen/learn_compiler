# Research: sources/bpf-next/include/net/netns/unix.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/unix.h`
Defines per-netns UNIX-domain socket table storage and the `sysctl_max_dgram_qlen` knob. It is a small container; synchronization is via table spinlocks plus the external sysctl/control paths.
