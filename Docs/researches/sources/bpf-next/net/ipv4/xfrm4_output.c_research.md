# Research: sources/bpf-next/net/ipv4/xfrm4_output.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_output.c`
- Purpose and role: IPv4 XFRM/IPsec transmit-side wrapper that routes packets through post-routing netfilter and XFRM output, plus local MTU error reporting.
- Important symbols and dependencies: `xfrm4_output()`, internal `__xfrm4_output()`, and `xfrm4_local_error()`; depends on `NF_HOOK_COND`, `dst_output()`, and `xfrm_output()`.
- Risks and study notes: logic is intentionally small but sensitive to reroute flag handling (`IPSKB_REROUTED`) and whether a dst carries an `xfrm_state`; local error uses inner header when encapsulated, which matters for PMTU/user-visible EMSGSIZE.
