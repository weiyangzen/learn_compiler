# Research: sources/bpf-next/net/ipv4/netfilter/ipt_REJECT.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ipt_REJECT.c`
- Purpose: iptables `REJECT` target for IPv4.
- Important symbols: `reject_tg()` maps configured reject type to ICMP unreachable generation or TCP reset via `nf_send_reset()`; `reject_tg_check()` bans obsolete `ECHOREPLY` and enforces TCP-only use for `IPT_TCP_RESET`; target is limited to `LOCAL_IN`, `FORWARD`, and `LOCAL_OUT` hooks in the `"filter"` table.
- Dependencies: xtables target ABI, IPv4 ICMP helpers from `nf_reject`, optional bridge-netfilter include path, skb hook context.
- Integration role: standard terminal target used by legacy iptables filter rules.
- Risks: response generation depends on current hook and packet properties; invalid table/protocol combinations are blocked only at rule-load time, so ABI validation is important.
- Study notes: the module is mostly a thin mapping layer over generic reject helpers.
