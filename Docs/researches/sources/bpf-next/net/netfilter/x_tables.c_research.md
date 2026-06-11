# Research: sources/bpf-next/net/netfilter/x_tables.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/x_tables.c`
- Purpose: central x_tables backend for registering matches/targets/tables, validating rule blobs, compat translation, per-net table state, and procfs exposure.
- Key symbols: `xt_register_*`, `xt_find_*`, `xt_check_match/target`, `xt_check_entry_offsets`, `xt_register_table`, `xt_replace_table`, `xt_hook_ops_alloc`, `xt_register_template`.
- Dependencies: per-family `struct xt_af` mutexed registries, per-net `struct xt_pernet`, optional `CONFIG_NETFILTER_XTABLES_COMPAT`, `CONFIG_NETFILTER_XTABLES_LEGACY`, `CONFIG_PROC_FS`.
- Integration role: all iptables/ip6tables/arptables/ebtables extensions plug into this file’s registration, lookup, user-copy, hook validation, and table lifecycle APIs.
- Risks/study notes: rule validation is heavily offset/alignment based; compat paths maintain offset delta tables; legacy table replacement relies on per-CPU seqcounts and memory barriers to swap rulesets safely.
