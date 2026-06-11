# Research: sources/bpf-next/net/ipv4/netfilter/nf_dup_ipv4.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_dup_ipv4.c`
- Purpose: helper that clones and reroutes an IPv4 packet copy to an alternate gateway/output interface.
- Important symbols: `nf_dup_ipv4_route()` resolves a route to the duplicate destination and installs it into the clone; `nf_dup_ipv4()` copies the skb, clears conntrack association, forces `IP_DF`, decrements TTL for ingress-side hooks, guards against recursion with `current->in_nf_duplicate`, and transmits the clone via `ip_local_out()`.
- Dependencies: routing, skb clone/head state, conntrack reset helpers, IPv4 output path, current-task recursion flag.
- Integration role: shared backend for duplication features such as xt_TEE or nftables dup for IPv4.
- Risks: duplication is best-effort and silently drops the clone on reroute failure; TTL decrement only on PRE_ROUTING/LOCAL_IN is deliberate loop mitigation but changes observable packet behavior.
- Study notes: packet copy intentionally becomes untracked to avoid polluting the original connection’s accounting/state.
