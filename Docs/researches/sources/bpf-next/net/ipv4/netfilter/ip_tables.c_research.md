# Research: sources/bpf-next/net/ipv4/netfilter/ip_tables.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ip_tables.c`
- Purpose: legacy IPv4 iptables core: packet interpreter, rule/match/target validation, userspace replace/get ABI, compat translation, per-net xtables protocol init, and table registration helpers used by concrete table modules.
- Important symbols: `ipt_do_table()` is the hot-path evaluator over `struct ipt_entry`; `ip_packet_match()` handles fast header/interface/protocol/fragment checks; `translate_table()` validates and resolves a user-supplied ruleset; `find_check_match()` / `check_target()` bind xt matches/targets; `do_replace()` / `do_add_counters()` implement setsockopt mutation; compat path translates 32-bit layouts; `ipt_register_table()` and unregister helpers manage builtin tables.
- Dependencies: xtables core, socket option ABI (`IPT_SO_*`), per-cpu counters, jump-stack logic, optional `CONFIG_NETFILTER_XT_TARGET_TRACE` tracing, optional `CONFIG_NETFILTER_XTABLES_COMPAT`, and many target/match modules loaded on demand.
- Integration role: foundational engine behind `iptable_filter`, `iptable_mangle`, `iptable_nat`, `iptable_raw`, and `iptable_security`; also exports symbols used by other IPv4 netfilter modules.
- Risks: very ABI- and concurrency-sensitive. Userspace table blobs are validated in multiple passes; chain-source marking prevents loops; evaluator uses per-cpu jump stacks and recorder seqcounts, so stack sizing and counter snapshots matter. NAT/mangle modules assume this engine preserves skb/header coherence.
- Study notes: the file splits cleanly into three concerns: hot-path evaluator, ruleset validation/translation, and userspace ABI/compat plumbing.
