# Research: sources/bpf-next/include/net/nexthop.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nexthop.h`
- Purpose: core in-kernel API for IPv4/IPv6/FDB nexthop objects, groups, resilient groups, notifier payloads, and lookup/selection helpers.
- Important symbols: `struct nh_config` is the netlink/config input shape; `struct nh_info` is a resolved single nexthop; `struct nh_group`, `struct nh_grp_entry`, `struct nh_res_table` model multipath and resilient hashing; `struct nexthop` is the refcounted top-level object. Inline helpers such as `nexthop_get/put`, `nexthop_is_fdb`, `nexthop_fib_nhc`, `nexthop_get_nhc_lookup`, `nexthop_path_fib6_result` are the main read-side API.
- Dependencies: tightly coupled to FIB internals (`fib_nh_common`, `fib_info`, `fib6_nh`), rtnetlink/RCU rules, per-netns storage, and notifier consumers that react to `enum nexthop_event_type`.
- Integration role: this header bridges route lookup, route installation, FDB offload, and hardware-notification paths. The notifier structs provide a stable internal contract for drivers/switchdev-like listeners.
- Risks/study notes: many helpers require `rcu_read_lock()` or RTNL and assume correct `is_group` branching; group helpers may return `NULL` for invalid path indexes; flexible arrays use `__counted_by`; resilient groups add timer/work based rebalance state that is easy to misuse if lifetime rules are missed.
