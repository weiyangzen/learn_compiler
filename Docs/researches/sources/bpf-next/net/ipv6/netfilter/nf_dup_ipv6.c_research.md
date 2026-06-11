# Research: sources/bpf-next/net/ipv6/netfilter/nf_dup_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_dup_ipv6.c`
- Purpose: core IPv6 packet duplication helper, extracted from older `xt_TEE` logic.
- Important symbols/config: `nf_dup_ipv6_route()` builds a `flowi6` toward a configured gateway and optional output interface, then replaces `skb_dst`. Exported API is `nf_dup_ipv6()`.
- Integration role: `nf_dup_ipv6()` clones the skb with `pskb_copy()`, clears conntrack state to `IP_CT_UNTRACKED` when enabled, decrements hop limit for inbound hooks, reroutes the clone, and sends it via `ip6_local_out()`.
- Dependencies: IPv6 routing (`ip6_route_output`), destination cache helpers, conntrack reset APIs, `current->in_nf_duplicate` recursion guard.
- Risks/study notes: the recursion guard prevents duplicate-trigger loops. Hop limit is decremented only for `PRE_ROUTING`/`LOCAL_IN`, matching the fact the duplicate is reinjected as locally originated output.
