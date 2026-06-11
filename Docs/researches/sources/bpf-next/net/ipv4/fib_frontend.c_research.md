# Research: sources/bpf-next/net/ipv4/fib_frontend.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/fib_frontend.c`
Purpose: IPv4 FIB control-plane frontend. It manages FIB table creation/lookup, route ioctl/rtnetlink parsing, source validation/RPF checks, address-type queries, per-net FIB lifecycle, and reaction to device/address notifier events.

Important symbols/configuration: `fib_new_table()` / `fib_get_table()` allocate and find tables; `fib_unmerge()` splits merged local/main tables when policy rules require it; `__inet_dev_addr_type()` backs `inet_addr_type*()` helpers; `fib_validate_source()` / `__fib_validate_source()` implement martian/RPF logic; `rtentry_to_fib_config()` and `rtm_to_fib_config()` convert legacy ioctl and rtnetlink requests into `struct fib_config`; `inet_rtm_newroute()`, `inet_rtm_delroute()`, `inet_dump_fib()` expose routing netlink operations; `fib_magic()`, `fib_add_ifaddr()`, `fib_del_ifaddr()`, `fib_modify_prefix_metric()` synthesize kernel-managed local/broadcast/prefix routes from interface address state.

Dependencies: `devinet.c` address events and lookups, FIB tables/trie/semantics modules, l3mdev/VRF helpers, nexthop/LWT validation, route cache flushing, notifier infrastructure, and netlink FIB lookup socket support (`NETLINK_FIB_LOOKUP`).

Integration role: it is the orchestration layer between interface state, user-space route configuration, per-netns FIB tables, and runtime routing validation. It registers route rtnetlink handlers and listens to device and inetaddr notifiers to keep kernel-generated routes aligned with address/device transitions.

Risks: local/main table merge/unmerge behavior affects rule semantics and route visibility. The source-validation path is performance-sensitive and correctness-critical; it conditionally shortcuts full FIB lookup based on rule/local-route state. Automatic route generation/deletion from interface addresses has complex edge cases around secondaries, broadcast addresses, and VRFs.

Study notes: read `fib_add_ifaddr()` and `fib_del_ifaddr()` together with `devinet.c` insertion/deletion paths. For packet-path behavior, `fib_validate_source()` and `fib_compute_spec_dst()` are the main runtime consumers of FIB state.
