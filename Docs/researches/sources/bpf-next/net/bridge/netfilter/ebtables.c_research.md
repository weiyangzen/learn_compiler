# Research: sources/bpf-next/net/bridge/netfilter/ebtables.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebtables.c`
Purpose: legacy ebtables core: table storage, userspace sockopt ABI, entry validation/translation, rule execution engine, compat translation, per-net table registration, and extension/module loading.

Important symbols/configuration: `ebt_do_table()` is the main interpreter with base-chain traversal, user-defined chain stack, match/watcher/target dispatch, and per-CPU counters; `translate_table()` plus helpers validate entry layout, hooks, chain loops, targets, and extension ownership; `do_replace()` / `do_ebt_get_ctl()` / `do_ebt_set_ctl()` implement the userspace control plane; `ebt_register_table()` and `ebt_register_template()` provide table module integration.

Dependencies and integration: deeply tied to xtables match/target APIs, bridge private device lookup for logical in/out tests, per-net namespaces, sockopt registration, auditing, and extensive 32-bit compat glue; runtime module autoload uses `"ebt_%s"` and `"ebtable_%s"` naming.

Risks: this is the most ABI- and safety-sensitive file in the subset. It parses attacker-controlled binary blobs, performs offset arithmetic, supports variable-size matches like `among`, and has a second full compat translation path; loop detection, userspace size accounting, and reference cleanup correctness are all critical.

Study notes: best read in phases: execution engine, validation/translation, replacement/update control plane, then compat path. Many “weird” details in extension files exist because this core preserves an old userspace binary ABI.
