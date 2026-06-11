# Research: sources/bpf-next/net/ipv6/xfrm6_policy.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_policy.c`
IPv6 XFRM policy/address-family support. It provides dst lookup, source address selection, xfrm dst operations, per-net sysctl setup, and subsystem init/teardown.

Important symbols and configuration:
- `xfrm6_dst_lookup`, `xfrm6_get_saddr`, `xfrm6_fill_dst` implement AF_INET6 policy callbacks.
- `xfrm6_dst_ops_template` defines dst operations like PMTU update, redirect, destroy, ifdown, and local output.
- `xfrm6_policy_afinfo` is registered/unregistered by `xfrm6_policy_init/fini`.
- `CONFIG_SYSCTL` gates `xfrm6_gc_thresh` registration under `net/ipv6`.

Dependencies and integration role:
- Depends on IPv6 routing (`ip6_route_output`, `ipv6_dev_get_saddr`, `ip6_blackhole_route`), dst core, l3mdev helpers, and generic xfrm policy registration.
- `xfrm6_init` composes policy, state, protocol, pernet ops, and NAT keepalive initialization.

Risks and study notes:
- `xfrm6_fill_dst` copies selected route state into xfrm dst and preserves uncached rt6 linkage; lifetime/ifdown behavior is nontrivial.
- Init/unwind ordering in `xfrm6_init` is explicit and worth following when tracking registration failures.
