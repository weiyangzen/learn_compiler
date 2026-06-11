# Research: sources/bpf-next/include/linux/netfilter_ipv6/ip6_tables.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_ipv6/ip6_tables.h`
- Purpose: IPv6 iptables backend declarations.
- Key symbols: `ip6t_alloc_initial_table()`, `ip6t_register_table()`, unregister helpers, `ip6t_do_table()`, `compat_ip6t_entry`.
- Dependencies/integration: IPv6 peer of `ip_tables.h`, sharing xtables backend concepts.
- Risks/study notes: compat entry layout must match userspace/kernel translation code.
