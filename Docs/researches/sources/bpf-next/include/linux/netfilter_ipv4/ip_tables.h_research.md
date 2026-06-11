# Research: sources/bpf-next/include/linux/netfilter_ipv4/ip_tables.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_ipv4/ip_tables.h`
- Purpose: IPv4 iptables backend declarations.
- Key symbols: `ipt_register_table()`, unregister helpers, `ipt_standard`, `ipt_error`, init macros, `ipt_do_table()`, compat entry helper.
- Dependencies/integration: wraps x_tables for IPv4 rule tables and execution.
- Risks/study notes: like ARP/IPv6 variants, target and next offsets are structural invariants for rule blob parsing.
