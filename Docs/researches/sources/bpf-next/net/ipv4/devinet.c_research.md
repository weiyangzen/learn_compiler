# Research: sources/bpf-next/net/ipv4/devinet.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/devinet.c`
Purpose: core IPv4 interface-address management for `struct in_device` / `struct in_ifaddr`. It owns device-level IPv4 config defaults, address hash tables, ioctl and rtnetlink handlers for add/delete/dump, notifier chains, lifetime expiry work, sysctl registration, and device event reactions.

Important symbols/configuration: `ipv4_devconf` and `ipv4_devconf_dflt` seed per-device/per-netns config; `ifa_ipv4_policy` validates address netlink attrs; `inet_addr_hash()`, `inet_hash_insert/remove()`, `inet_lookup_ifaddr_rcu()` back the namespace address hash; `__inet_insert_ifa()` and `__inet_del_ifa()` implement ordered primary/secondary address insertion, promotion, notifications, and route side effects; `check_lifetime()` expires or deprecates addresses; `devinet_ioctl()`, `inet_rtm_newaddr()`, `inet_rtm_deladdr()`, `inet_dump_ifaddr()`, `inet_netconf_*()` expose user/kernel control paths. `CONFIG_SYSCTL` gates a large sysctl surface and `CONFIG_IP_MULTICAST` gates multicast autojoin.

Dependencies: heavily coupled to rtnetlink/RCU, FIB helpers (`fib_add_ifaddr`, `fib_del_ifaddr`, `fib_modify_prefix_metric`), IGMP/multicast helpers, ARP/neigh params, namespace state in `net->ipv4`, and notifier consumers via `inetaddr_chain` / validator chain.

Integration role: this is the frontend that turns device registration, ioctl/netlink requests, and sysctl changes into authoritative IPv4 address state, route updates, multicast membership changes, and netlink notifications. `fib_frontend.c` depends on its address lifecycle hooks; many source-address selection helpers exported here are reused by routing/output paths.

Risks: address list mutation is subtle because of RCU + RTNL split ownership, primary/secondary promotion rules, and ordering assumptions during notifier/FIB updates. Lifetime handling batches state changes and requeues work, so timestamp/flag races matter. Sysctl writes can trigger route-cache flushes and LRO disabling; failures during device init must unwind partially initialized `in_device`s cleanly.

Study notes: trace `inetdev_init()`/`inetdev_destroy()` first, then `inet_rtm_to_ifa()` -> `__inet_insert_ifa()` and `__inet_del_ifa()` -> notifier/FIB calls. The comments around “send message first, then call notifier” explain an important netlink consistency contract.
