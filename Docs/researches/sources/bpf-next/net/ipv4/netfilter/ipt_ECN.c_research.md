# Research: sources/bpf-next/net/ipv4/netfilter/ipt_ECN.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ipt_ECN.c`
- Purpose: iptables mangle target for modifying IPv4 ECN bits in IP and TCP headers.
- Important symbols: `set_ect_ip()` rewrites IP TOS ECN bits and updates IP checksum; `set_ect_tcp()` rewrites TCP `ECE`/`CWR` bits and updates transport checksum; `ecn_tg()` dispatches both operations; `ecn_tg_check()` validates configuration and requires TCP protocol match when TCP bits are requested.
- Dependencies: writable skb helpers, IPv4/TCP header access, checksum replacement helpers, `struct ipt_ECN_info` target ABI, xtables target registration.
- Integration role: target module for `"mangle"` table rules.
- Risks: writable-header assumptions are explicit and failure drops the packet; TCP edits require a non-fragmented, sufficiently present TCP header. Validation quality depends on the meaning of `IPT_ECN_OP_MASK` from the ABI header.
- Study notes: good small example of safe header mutation with checksum repair.
