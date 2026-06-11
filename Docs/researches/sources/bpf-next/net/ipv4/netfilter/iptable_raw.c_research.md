# Research: sources/bpf-next/net/ipv4/netfilter/iptable_raw.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/iptable_raw.c`
- Purpose: concrete IPv4 `raw` table module.
- Important symbols: module parameter `raw_before_defrag` selects between normal `NF_IP_PRI_RAW` and earlier `NF_IP_PRI_RAW_BEFORE_DEFRAG`; `iptable_raw_table_init()` chooses the table definition accordingly; module init registers template and hook ops for the chosen priority.
- Dependencies: `ip_tables.c`, xtables template/hook-op helpers, netfilter hook priority constants.
- Integration role: provides the raw table, especially for early NOTRACK/TRACE decisions.
- Risks: `raw_before_defrag` materially changes when rules see fragments versus reassembled packets; module exit always unregisters `&packet_raw`, so correctness relies on xt template internals tolerating the chosen table identity.
- Study notes: the priority switch is the main behavior to track here.
