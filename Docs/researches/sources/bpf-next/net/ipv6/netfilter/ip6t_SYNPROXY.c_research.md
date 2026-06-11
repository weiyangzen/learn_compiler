# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_SYNPROXY.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_SYNPROXY.c`
Purpose: IPv6 `SYNPROXY` xtables target that intercepts TCP handshakes and uses syncookies.

Important symbols/configuration: `synproxy_tg6` validates TCP checksum, parses SYN options, sends synthetic SYN-ACKs for initial SYNs, and validates client ACKs; `synproxy_tg6_check` enforces TCP-only rules and acquires conntrack/synproxy per-net setup; `synproxy_tg6_destroy` tears that setup down.

Dependencies: xt_SYNPROXY ABI, netfilter conntrack, shared `nf_synproxy` helpers, IPv6 checksum helper `nf_ip6_checksum`.

Integration role: front-line anti-SYN-flood logic for IPv6 in local-in/forward hooks, offloading handshake establishment before packets reach the protected endpoint.

Risks: handshake correctness depends on option parsing and per-net synproxy init; target steals packets (`NF_STOLEN`) after transmitting synthetic responses, so hook ordering and conntrack expectations matter.

Study notes: the file is short because most protocol machinery is shared in `nf_synproxy`; focus on entry constraints and control flow for SYN vs ACK.
