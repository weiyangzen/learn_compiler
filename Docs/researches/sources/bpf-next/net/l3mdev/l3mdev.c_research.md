# Research: sources/bpf-next/net/l3mdev/l3mdev.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/l3mdev/l3mdev.c`
Provides the core L3 master-device helper API: registration of per-type table lookup callbacks, resolution of master ifindex/FIB table, link-scope IPv6 lookup, fib-rule matching, and flow rewriting for l3mdev-aware routing. Important symbols are `l3mdev_table_lookup_register/unregister`, `l3mdev_ifindex_lookup_by_table_id`, `l3mdev_master_ifindex_rcu`, `l3mdev_fib_table_rcu`, `l3mdev_link_scope_lookup`, and `l3mdev_update_flow`; dependencies are `net_device` upper/master relationships, RCU lookups, `fib_rules`, and device-provided `l3mdev_ops`. Integration role is shared routing glue for features like VRF; study the lock split (`spin_lock` for handler table vs RCU for device graph), const-cast workarounds around `netdev_master_upper_dev_get_rcu`, and the semantic rewrite where `flowi_oif` is zeroed when it names an L3 master.
