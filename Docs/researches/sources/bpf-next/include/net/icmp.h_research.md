# Research: sources/bpf-next/include/net/icmp.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/icmp.h`
- Purpose: IPv4 ICMP interface and stats helpers.
- Important symbols: `struct icmp_err`, global error conversion table, SNMP stat macros, send helpers (`__icmp_send`, `icmp_send`, `icmp_ndo_send`), receive/error/init APIs, and `icmp_build_probe()`.
- Dependencies/integration: uses `inet_skb_parm`/`IPCB` metadata from IPv4 receive paths; NAT changes `icmp_ndo_send()` behavior behind `CONFIG_NF_NAT`.
- Risks/study notes: the non-NAT `icmp_ndo_send()` stub synthesizes a zeroed `inet_skb_parm`, so callers must not assume richer context there.
