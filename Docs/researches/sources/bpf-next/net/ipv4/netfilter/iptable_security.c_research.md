# Research: sources/bpf-next/net/ipv4/netfilter/iptable_security.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/iptable_security.c`
- Purpose: concrete IPv4 `security` table module for MAC/security policy separation.
- Important symbols: `security_table` defines LOCAL_IN/FORWARD/LOCAL_OUT hooks at `NF_IP_PRI_SECURITY`; init/exit follow the standard xtables template plus hook-op pattern.
- Dependencies: `ip_tables.c`, xtables helpers, LSM/MAC policy userspace expecting the security table.
- Integration role: standard legacy security table instance layered over the generic iptables engine.
- Risks: minimal in this wrapper; semantics come from installed rules and hook priority relative to other tables.
- Study notes: almost identical to `iptable_filter.c` minus policy tweaks.
