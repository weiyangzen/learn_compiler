# Research: sources/bpf-next/net/ipv6/protocol.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/protocol.c`
- Purpose: global registration tables for IPv6 next-header protocol handlers and offload handlers.
- Important symbols/config: `inet6_protos[]` exists only when `CONFIG_IPV6` is enabled; `inet6_offloads[]` always exists here. Registration/removal uses `cmpxchg()` on array slots indexed by protocol number.
- Integration role: `inet6_add_protocol()` / `inet6_del_protocol()` manage dispatch handlers such as the fragment reassembly protocol. `inet6_add_offload()` / `inet6_del_offload()` do the same for GRO/GSO/offload handlers.
- Dependencies: RCU-visible arrays plus `synchronize_net()` on deletion to flush concurrent readers.
- Risks/study notes: only one handler per protocol slot is supported; add returns `-1` on collision rather than chaining. Deletion is exact-pointer based.
