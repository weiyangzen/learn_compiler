# Research: sources/bpf-next/net/ipv4/nexthop.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/nexthop.c`
- Purpose: main generic nexthop object subsystem for IPv4/IPv6 routing: netlink CRUD, groups, resilient groups, notifier fanout, bucket management, device tracking, and per-net lifecycle.
- Important symbols/configuration: netlink policies `rtm_nh_policy_*`; object alloc/free paths (`nexthop_alloc`, `nexthop_create`, `nexthop_create_group`, `nexthop_free_rcu`); lookup and insertion (`nexthop_find_by_id`, `insert_nexthop`, `replace_nexthop`, `remove_nexthop`); notifier marshalling (`call_nexthop_notifiers`, `register_nexthop_notifier`); resilient hashing machinery (`nh_res_table_*`, bucket notify/migrate/upkeep); route-facing validators (`fib_check_nexthop`, `fib6_check_nexthop`); rtnetlink handlers for `RTM_*NEXTHOP` and `RTM_*NEXTHOPBUCKET`.
- Dependencies/configuration: heavy integration with rtnetlink, FIB/FIB6, lwtunnel encap, per-net namespaces, netdevice notifier events, RCU, workqueues, blocking notifier chains, and neighbor reachability. Resilient group behavior is configurable via bucket count, idle timer, and unbalanced timer.
- Integration role: central kernel control plane for reusable nexthop objects and groups referenced by IPv4/IPv6 routes and potentially offloaded by drivers via notifier APIs and HW flag APIs.
- Risks: concurrency is intricate, especially resilient-table mutations shared across RTNL writers, delayed work, and RCU readers; replacement/removal performs multi-stage notifier and rollback logic; user API validation is extensive but subtle; bucket migration can be vetoed by listeners unless forced, leaving mixed SW/HW state signaled via flags.
- Study notes: read in layers: 1) netlink parsing/validation, 2) single/group object creation, 3) replace/remove paths, 4) resilient-table upkeep. The resilient group logic is the hardest part and drives much of the file’s complexity.
