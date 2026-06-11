# Research: sources/bpf-next/net/ipv4/netfilter/arptable_filter.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/arptable_filter.c`
- Purpose: defines the builtin ARP `filter` table module.
- Important symbols: `packet_filter` declares valid hooks (`IN`, `OUT`, `FORWARD`); `arptable_filter_table_init()` allocates initial table and registers it; per-net exit hooks unregister it safely; module init registers the table template and allocates netfilter hook ops via `xt_hook_ops_alloc()`.
- Dependencies: `arp_tables.c` core exports (`arpt_alloc_initial_table`, `arpt_register_table`, `arpt_do_table`), xtables template support, per-net subsystem registration.
- Integration role: this is the concrete legacy `arptables` filter table instance layered on the generic ARP rule engine.
- Risks: mostly lifecycle wiring; failure paths must unregister template and free hook ops in the right order.
- Study notes: compare with `iptable_filter.c`; it is the ARP analogue with much less special logic.
