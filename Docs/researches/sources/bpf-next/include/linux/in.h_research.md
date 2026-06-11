# Research: sources/bpf-next/include/linux/in.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/in.h`
Purpose: kernel-side IPv4 helpers layered on top of UAPI `in.h`.  
Important symbols: `proto_ports_offset()` and a set of inline address classifiers for loopback, multicast, private ranges, link-local, test nets, etc.  
Dependencies/integration: used across networking code for fast classification of `__be32` IPv4 addresses.  
Risks/study notes: helpers operate on network-byte-order addresses and use `htonl()` masks, so callers must not pass host-order values.
