# Research: sources/bpf-next/net/netfilter/xt_l2tp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_l2tp.c`
- Purpose: `l2tp` match for L2TPv2/L2TPv3 control/data packets, over UDP or direct IP encapsulation.
- Key symbols: `l2tp_udp_mt()` and `l2tp_ip_mt()` parse differing wire layouts into a normalized `struct l2tp_data`; `l2tp_match()` then checks type/version/TID/SID depending on protocol version and packet kind.
- Dependencies/integration: inspects IPv4 rule proto via `ipt_entry`, IPv6 via `ip6t_entry`; IPv6 runtime parsing uses `ipv6_find_hdr()`.
- Risks/study notes: validation is nontrivial: at least one meaningful selector must be present, version 2 forbids IP encapsulation, and v2 TID/SID must fit 16 bits. Good file for ABI study because match behavior depends heavily on flag combinations.
