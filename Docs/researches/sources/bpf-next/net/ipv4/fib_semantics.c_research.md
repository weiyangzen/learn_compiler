# Research: sources/bpf-next/net/ipv4/fib_semantics.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/fib_semantics.c`
Purpose: core IPv4 route semantics and nexthop management. It owns `fib_info` creation/deduplication/lifetime, nexthop validation, route netlink serialization, dead/linkdown synchronization, path selection, prefsrc derivation, and multipath balancing.

Important symbols/configuration: `fib_props[]` maps route types to scope/error semantics; `fib_nh_common_release()`, `fib_nh_init()`, `fib_check_nh*()` validate and own nexthop/device/gateway state; `fib_info_hash_*()` and `fib_find_info*()` deduplicate `fib_info`; `fib_create_info()` is the central route-object constructor; `fib_metrics_match()` and `fib_nh_match()` compare existing routes; `fib_dump_info()` and `rtmsg_fib()` emit rtnetlink messages; `fib_sync_down_addr()`, `fib_sync_down_dev()`, `fib_sync_up()`, `fib_sync_mtu()` propagate address/device changes into nexthop/route state; `fib_select_default()`, `fib_select_multipath()`, and `fib_select_path()` choose output paths; `fib_result_prefsrc()` derives source addresses using `dev_addr_genid`.

Dependencies: device/address helpers from `devinet.c`, FIB frontend/table code, neighbour/ARP/ND state, lwtunnel/nexthop objects, IPv6 gateway validation for cross-family via routes, route metrics, and notifier code.

Integration role: this is the semantic heart below rtnetlink parsing and above trie storage. `fib_frontend.c` produces `fib_config`; this file turns it into validated reusable `fib_info` objects and maintains their operational state as devices, neighbours, and addresses change.

Risks: object lifetime is RCU-heavy and split across `fib_treeref`, `fib_clntref`, device trackers, percpu route caches, and nexthop exception tables. Nexthop validation mixes scope rules, recursive gateway resolution, ONLINK overrides, and cross-family gateway support. Multipath rebalance and dead/linkdown propagation alter route usability dynamically and can affect selection without changing table contents.

Study notes: the highest-value reading order is `fib_create_info()` -> `fib_nh_init()/fib_check_nh*()` -> `fib_find_info()` -> `fib_select_path()`. The long gateway-scope comment is the design key for understanding why the nexthop validation code is so complex.
