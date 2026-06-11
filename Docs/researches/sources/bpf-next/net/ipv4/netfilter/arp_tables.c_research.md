# Research: sources/bpf-next/net/ipv4/netfilter/arp_tables.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/arp_tables.c`
- Purpose: ARP equivalent of `ip_tables.c`: rule-table interpreter, userspace table replacement/get APIs, compat translation, target registration, and per-net xtables protocol init for `NFPROTO_ARP`.
- Important symbols: `arpt_do_table()` is the hot-path rule walker; `arp_packet_match()` implements ARP header/device/IP matching; `translate_table()` validates userspace rule blobs and resolves targets; `do_replace()` / `do_add_counters()` handle setsockopt mutations; compat helpers translate 32-bit user layouts; `arpt_register_table()` installs builtin ARP tables and hooks.
- Dependencies: xtables core, `struct arpt_entry` ABI, per-cpu counters/recseq, sockopt interface (`ARPT_SO_*`), module/target lookup, and optional `CONFIG_NETFILTER_XTABLES_COMPAT`.
- Integration role: base engine used by `arptable_filter` and `arpt_mangle`; exposes stable userspace ABI for arptables-legacy.
- Risks: userspace-provided table blobs undergo complex validation and chain-marking; mistakes here are ABI/security-sensitive. The evaluator depends on packet linearization being sufficient for `arp_hdr_len(dev)` and on correct jump-stack sizing.
- Study notes: structurally mirrors `ip_tables.c`, so reading one helps with the other; main ARP-specific logic is in `arp_packet_match()` and ABI structs.
