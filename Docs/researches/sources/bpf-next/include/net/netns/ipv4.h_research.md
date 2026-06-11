# Research: sources/bpf-next/include/net/netns/ipv4.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/ipv4.h`
This is the large per-netns IPv4/TCP/UDP/routing/sysctl state container, with explicit cacheline grouping comments for hot tunables, routing tables, peer/fqdir pointers, and a very broad set of protocol knobs. It is performance-sensitive and concurrency-heavy storage rather than logic; study notes should focus on the cacheline annotations, config-dependent members, and the mixture of raw values, RCU pointers, atomics, and externally protected lists/tables.
