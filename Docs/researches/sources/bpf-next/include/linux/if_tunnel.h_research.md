# Research: sources/bpf-next/include/linux/if_tunnel.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_tunnel.h`
- Purpose: small internal tunnel helper header.
- Important symbols: `for_each_ip_tunnel_rcu()` iteration macro.
- Dependencies/integration: depends on IP/IPv6 types, UAPI tunnel definitions, and RCU-protected linked tunnel lists.
- Risks: the macro assumes RCU read-side protection and a `next` pointer convention on tunnel objects.
- Study notes: this is an iteration convenience header, not a protocol-definition header.
