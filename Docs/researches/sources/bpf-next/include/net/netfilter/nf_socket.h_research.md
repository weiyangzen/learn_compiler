# Research: sources/bpf-next/include/net/netfilter/nf_socket.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_socket.h`
A small declaration header for slow-path socket lookup helpers `nf_sk_lookup_slow_v4()` and `_v6()`. Its role is late socket association for skb/netfilter paths; actual lookup cost and policy live outside this header.
