# Research: sources/bpf-next/include/net/inet6_hashtables.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet6_hashtables.h`
- Purpose: IPv6 socket hash-table lookup helpers paralleling the IPv4 `inet_hashtables` logic.
- Important symbols: IPv6 ehash function types, established/listener/reuseport lookup declarations, `__inet6_lookup()`, `inet6_steal_sock()`, `__inet6_lookup_skb()`, and `inet6_match()`.
- Dependencies/integration: only present when `CONFIG_IPV6` is enabled; depends on IPv6 address hashing, reuseport logic, and skb fast-path socket stealing.
- Risks/study notes: fast path distinguishes refcounted established hits from unrefcounted listener/reuseport selections; address/device matching semantics mirror IPv4 but with full `in6_addr` comparisons.
