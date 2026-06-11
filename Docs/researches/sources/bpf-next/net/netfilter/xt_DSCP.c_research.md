# Research: sources/bpf-next/net/netfilter/xt_DSCP.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_DSCP.c`
- Purpose: `DSCP` and revision-1 `TOS` targets for modifying IPv4/IPv6 DS field bits.
- Key symbols: `dscp_tg/dscp_tg6`, `tos_tg/tos_tg6`, `dscp_tg_check()`, registrations in `mangle`.
- Dependencies: `ipv4_get/change_dsfield`, `ipv6_get/change_dsfield`, skb writability helpers, `xt_DSCP_info` and `xt_tos_target_info`.
- Integration role: packet header mutator for QoS/policy routing workflows.
- Risks/study notes: DSCP preserves ECN via `XT_DSCP_ECN_MASK`; TOS path computes `nv` by mask/xor semantics, so study UAPI meaning of `tos_mask`/`tos_value` before assuming “set” behavior.
