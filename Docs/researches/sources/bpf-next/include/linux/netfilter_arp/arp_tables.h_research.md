# Research: sources/bpf-next/include/linux/netfilter_arp/arp_tables.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_arp/arp_tables.h`
- Purpose: ARP table backend types and helpers built on x_tables.
- Key symbols: `arpt_standard`, `arpt_error`, init macros, table register/unregister APIs, `arpt_do_table()`, compat entry helper.
- Dependencies/integration: embeds `arpt_entry` plus xt standard/error targets; backend mirrors `ip_tables` structure but for ARP hooks.
- Risks/study notes: entry/target offsets are structural contract fields; compat layout differs for 32-bit tasks.
