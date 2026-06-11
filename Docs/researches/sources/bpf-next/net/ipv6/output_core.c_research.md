# Research: sources/bpf-next/net/ipv6/output_core.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/output_core.c`
- Purpose: small core IPv6 output helpers used even when full IPv6 support is modular/static, especially around GSO/GRO and packet output.
- Important symbols/config: `ipv6_proxy_select_ident()` and `ipv6_select_ident()` generate fragment identifiers via `__ipv6_select_ident()`, which currently returns `get_random_u32_above(0)`. `ip6_find_1stfragopt()` locates the first fragmentable extension-header position.
- Integration role: `__ip6_local_out()` finalizes payload length, initializes `IP6CB(skb)->nhoff`, passes through `l3mdev_ip6_out()`, then runs the `NF_INET_LOCAL_OUT` hook chain. `ip6_local_out()` follows with `dst_output()` if the hook path returns `1`.
- Dependencies: IPv6 header helpers, netfilter hook API, l3 master device handoff.
- Risks/study notes: `ip6_find_1stfragopt()` has nuanced extension-header ordering logic, especially around routing headers and destination options. `ipv6_proxy_select_ident()` exists specifically for broken UFO clients that omit a fragment ID.
