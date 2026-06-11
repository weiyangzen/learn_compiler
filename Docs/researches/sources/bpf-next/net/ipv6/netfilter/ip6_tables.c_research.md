# Research: sources/bpf-next/net/ipv6/netfilter/ip6_tables.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6_tables.c`
Purpose: legacy ip6tables engine for IPv6. It handles table registration, rule translation/validation, packet traversal, socket option ABI, compat32 translation, counter management, and built-in targets.

Important symbols/configuration: fast path `ip6t_do_table`; match prefilter `ip6_packet_match`; user/kernel translation via `translate_table`, `find_check_entry`, `mark_source_chains`; userspace ABI via `do_ip6t_set_ctl`, `do_ip6t_get_ctl`, `get_info`, `get_entries`, `do_replace`, `do_add_counters`; registration helpers `ip6t_register_table`, `ip6t_unregister_table_*`; built-in targets `XT_STANDARD_TARGET` and `XT_ERROR_TARGET`.

Dependencies: xtables core, nf sockopt ABI, per-net proto init, compat layer, proc/module/capability helpers, IPv6 header parsing (`ipv6_find_hdr`), and many xt helper APIs for offsets, counters, and module lookup.

Integration role: central runtime for all legacy IPv6 ip6tables tables/modules. Table-specific modules register hooks and initial rule blobs against this engine.

Risks: high-complexity ABI translation code, especially compat mode and jump offset rewriting; traversal correctness depends on validated offsets and stack bounds; module refcounting is manual and spread across translation/cleanup/replace paths; packet fast path is performance critical and any extra work here affects all legacy IPv6 filtering.

Study notes: read `ip6t_do_table` first, then `translate_table` and `find_check_entry` to understand how userspace blobs become safe kernel rule graphs. The compat half is separate and can be skipped initially unless ABI work matters.
