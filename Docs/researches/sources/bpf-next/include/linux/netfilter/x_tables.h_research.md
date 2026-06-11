# Research: sources/bpf-next/include/linux/netfilter/x_tables.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/x_tables.h`
- Purpose: core iptables/x_tables extension framework declarations for matches, targets, tables, counters, compat conversion, and per-CPU recursion control.
- Key symbols: `xt_action_param`, `xt_match`, `xt_target`, `xt_table`, `xt_table_info`, registration/find APIs, `xt_write_recseq_begin/end()`, counter helpers, compat structs/APIs.
- Dependencies/integration: central glue for IPv4/IPv6/ARP bridge tables; table backends call these helpers to register extensions and execute rules.
- Risks/study notes: memory layout fields like `matchsize/usersize/compatsize` are ABI-sensitive; recursion seqcount and `xt_tee_enabled` are performance-critical; interface-name compare helper assumes aligned fixed-size `IFNAMSIZ`.
