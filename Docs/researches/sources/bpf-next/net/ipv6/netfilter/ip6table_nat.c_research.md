# Research: sources/bpf-next/net/ipv6/netfilter/ip6table_nat.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6table_nat.c`
- Purpose: legacy IPv6 `nat` table support for `ip6tables`. It provides the `"nat"` xtable and wires it into NAT-specific hook registration.
- Important symbols/config: `nf_nat_ipv6_table.valid_hooks` includes `PRE_ROUTING`, `POST_ROUTING`, `LOCAL_OUT`, `LOCAL_IN`. `nf_nat_ipv6_ops[]` binds `ip6t_do_table` at `NF_IP6_PRI_NAT_DST` or `NF_IP6_PRI_NAT_SRC` depending on hook.
- Integration role: table creation (`ip6table_nat_table_init`) is separate from lookup-hook registration (`ip6t_nat_register_lookups`). Per-net private state `struct ip6table_nat_pernet` stores the duplicated `nf_hook_ops` array actually registered with `nf_nat_ipv6_register_fn()`.
- Dependencies: xtables table lookup (`xt_find_table`), NAT registration helpers, per-net generic storage (`net_generic` with `ip6table_nat_net_id`).
- Risks/study notes: init order matters and is documented in code: per-net storage must exist before calling `ip6t_nat_register_lookups()`. Cleanup is split between `.pre_exit` unregistering NAT hooks and `.exit` removing the table, which avoids teardown ordering bugs.
