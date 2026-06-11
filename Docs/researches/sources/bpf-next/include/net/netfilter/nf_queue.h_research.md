# Research: sources/bpf-next/include/net/netfilter/nf_queue.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_queue.h`
Defines `nf_queue_entry`, queue handler callbacks, and queue-selection hashing helpers for IPv4/IPv6/bridge packets before sending packets to userspace. The hashing helpers intentionally normalize direction so both directions land in the same queue, but IPv6/bridge hashing is lossy and header access failures collapse to `0`, which is a collision/fairness risk to remember.
