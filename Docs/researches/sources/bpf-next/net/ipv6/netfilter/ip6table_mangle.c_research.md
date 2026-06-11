# Research: sources/bpf-next/net/ipv6/netfilter/ip6table_mangle.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6table_mangle.c`
- Purpose: legacy `ip6tables` IPv6 `mangle` table module. It installs a table named `"mangle"` on the standard IPv6 netfilter hooks and dispatches rule evaluation through `ip6t_do_table()`.
- Important symbols/config: `MANGLE_VALID_HOOKS` covers `PRE_ROUTING`, `LOCAL_IN`, `FORWARD`, `LOCAL_OUT`, `POST_ROUTING`. `packet_mangler` sets `.af = NFPROTO_IPV6` and `.priority = NF_IP6_PRI_MANGLE`.
- Integration role: `ip6table_mangle_hook()` special-cases `NF_INET_LOCAL_OUT` via `ip6t_mangle_out()`. That path snapshots IPv6 src/dst, mark, hop limit, and first 32 bits of the header (version/traffic class/flow label) before rule evaluation, then forces `ip6_route_me_harder()` if those routing-relevant fields changed.
- Dependencies: xtables/netfilter registration helpers (`xt_register_template`, `xt_hook_ops_alloc`, `ip6t_register_table`), IPv6 header accessors, per-net namespace teardown via `pernet_operations`.
- Risks/study notes: the flowlabel snapshot is done via raw cast to `u_int32_t *`; it is intentionally coarse and includes version bits. The module has the usual three-part lifecycle: template registration, hook-op allocation, per-net table registration.
