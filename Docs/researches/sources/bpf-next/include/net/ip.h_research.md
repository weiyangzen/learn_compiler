# Research: sources/bpf-next/include/net/ip.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ip.h`
- Purpose: central IPv4 stack header exposing skb metadata, send/receive/fragmentation helpers, socket-cookie state, stats macros, RA chain hooks, and many inline policy routines.
- Important symbols: `struct inet_skb_parm`/`IPCB`, `struct ipcm_cookie`, fragmentation iter/state helpers, transmit helpers (`ip_append_data`, `ip_make_skb`, `ip_queue_xmit`), PMTU/DF/ID logic, multicast-address mapping helpers, and many socket/sysctl helpers.
- Dependencies/integration: pulls together `inet_sock`, routing, flow/flow_dissector, netns hashing, lwtunnel, SNMP, and IPv4 option handling.
- Risks/study notes: this is a major integration header with many ABI-like inline rules; pay attention to DSCP-vs-ECN separation (`ip4h_dscp()`), PMTU policy helpers, and fragment-user namespaces, since subtle policy bugs tend to originate here.
