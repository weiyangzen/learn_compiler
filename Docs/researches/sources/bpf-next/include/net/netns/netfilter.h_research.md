# Research: sources/bpf-next/include/net/netns/netfilter.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/netfilter.h`
Defines per-netns netfilter state: proc/sysctl headers, registered loggers, per-family hook arrays, and defragmentation user counts. It is the namespace anchor for hook dispatch, and the key study note is the widespread use of `__rcu` hook arrays whose exact shape depends on enabled netfilter families.
