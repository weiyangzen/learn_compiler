# Research: sources/bpf-next/net/ipv6/netfilter/ip6table_raw.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6table_raw.c`
- Purpose: legacy IPv6 `raw` table for `ip6tables`, used early in the packet path.
- Important symbols/config: `RAW_VALID_HOOKS` is only `PRE_ROUTING | LOCAL_OUT`. The module parameter `raw_before_defrag` switches the table priority between `NF_IP6_PRI_RAW` and `NF_IP6_PRI_RAW_BEFORE_DEFRAG`.
- Integration role: `ip6table_raw_table_init()` picks one of two `xt_table` descriptors based on the module parameter, then registers it with preallocated hook ops from `xt_hook_ops_alloc(table, ip6t_do_table)`.
- Dependencies: xtables registration, net namespace lifecycle hooks, module param infrastructure.
- Risks/study notes: `ip6table_raw_fini()` always unregisters `&packet_raw`, even if init used `packet_raw_before_defrag`; that may be correct if unregister is keyed by name/family, but it is the subtle point to verify when studying teardown behavior. The feature flag materially changes interaction with IPv6 defragmentation.
