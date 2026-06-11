# Research: sources/bpf-next/net/ipv4/netfilter/iptable_nat.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/iptable_nat.c`
- Purpose: concrete legacy IPv4 `nat` table module with NAT-core hook registration.
- Important symbols: `nf_nat_ipv4_table` defines hooks; `ipt_nat_register_lookups()` clones `nf_nat_ipv4_ops`, binds `priv` to the installed table, and registers each hook through NAT core (`nf_nat_ipv4_register_fn()`); `iptable_nat_table_init()` registers the table itself via `ipt_register_table(..., NULL)` and then installs NAT lookup hooks.
- Dependencies: generic `ip_tables.c` engine, NAT core (`nf_nat`), per-net generic storage (`iptable_nat_net_id`), per-net subsystem registration.
- Integration role: unlike filter/mangle/raw/security, NAT does not use `xt_hook_ops_alloc`; it registers through NAT core so translation happens at the proper priorities and lifecycle.
- Risks: two-layer setup means table registration can succeed while hook registration fails, requiring explicit rollback; hook memory is RCU-freed because unregister may overlap readers.
- Study notes: this is the clearest example of a concrete table module that cannot use the default xtables hook-registration path.
