# Research: sources/bpf-next/net/netfilter/xt_policy.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_policy.c`
- Purpose: `policy` match for IPsec/XFRM policy stacks on inbound or outbound packets.
- Key symbols: `match_xfrm_state()` checks addresses, proto, mode, SPI, reqid with per-field invert bits; `match_policy_in()` walks `skb_sec_path()` from inner to outer; `match_policy_out()` walks `skb_dst()->xfrm` chain.
- Dependencies/integration: tightly coupled to XFRM state structures and xtables `xt_policy_info` layout.
- Risks/study notes: return values are tri-state-ish (`-1` means “no policy context”), then remapped by `XT_POLICY_MATCH_NONE`; hook validation is essential because inbound and outbound policy views only exist on appropriate chains.
