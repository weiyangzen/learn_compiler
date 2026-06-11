# Research: sources/bpf-next/net/ipv6/netfilter/ip6table_security.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6table_security.c`
- Purpose: legacy IPv6 `security` table used by MAC/LSM-style policy separation from DAC-oriented filtering.
- Important symbols/config: `SECURITY_VALID_HOOKS` includes `LOCAL_IN`, `FORWARD`, `LOCAL_OUT`; `security_table.priority = NF_IP6_PRI_SECURITY`.
- Integration role: straightforward xtables table module: register template, allocate hook ops using `ip6t_do_table`, then enable per-net instances with `ip6t_register_table`.
- Dependencies: `ip6_tables.h`, slab/freeing of initial replacement table, per-net exit callbacks.
- Risks/study notes: this file is intentionally minimal compared with `mangle`/`nat`; no packet mutation or reroute logic is here, only table plumbing.
