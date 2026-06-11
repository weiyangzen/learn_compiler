# Research: sources/bpf-next/net/ipv6/netfilter/ip6table_filter.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6table_filter.c`
Purpose: legacy IPv6 `filter` table module and per-net bootstrap.

Important symbols/configuration: static table descriptor `packet_filter` for `INPUT/FORWARD/OUTPUT`; module parameter `forward` controls default FORWARD policy; `ip6table_filter_table_init` allocates the initial table and patches the second standard target verdict to match the module parameter; per-net init/exit register and unregister the table via `ip6t_register_table` and `ip6t_unregister_table_*`; hook ops are built from `xt_hook_ops_alloc(..., ip6t_do_table)`.

Dependencies: generic `ip6_tables.c` engine and xtables template infrastructure.

Integration role: concrete instantiation of the standard IPv6 filter table on top of the generic ip6tables engine.

Risks: unusual optimization in `ip6table_filter_net_init` skips explicit table init when `forward` is true, relying on template behavior; the module parameter affects only default FORWARD policy, which is easy to miss.

Study notes: this is representative of how specific legacy tables wrap the shared `ip6_tables` core with a table descriptor and bootstrap rules.
