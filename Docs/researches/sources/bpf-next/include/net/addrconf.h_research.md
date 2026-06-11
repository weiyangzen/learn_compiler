# Research: sources/bpf-next/include/net/addrconf.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/addrconf.h`
- Purpose: central internal IPv6 address configuration header, spanning SLAAC/PIO parsing, address lifetimes, multicast/anycast management, notifier APIs, and `inet6_dev`/`inet6_ifaddr` lifetime helpers.
- Important symbols: timing/lifetime constants, `struct prefix_info`, `struct ifa6_config`, `struct inet6_fill_args`, a very large set of address management prototypes, and numerous inline helpers for EUI-48/EUI-64 IDs, solicited-node multicast, timeout conversion, and refcount operations.
- ABI/config relevance: `static_assert(sizeof(struct prefix_info) == 32)` enforces RFC4861 PIO layout. Many helpers depend on `CONFIG_IPV6_MIP6`, `CONFIG_PROC_FS`, and efficient unaligned access macros.
- Integration role: shared internal API used throughout the IPv6 stack for address selection, validation, autoconf, neighbor/multicast interaction, and netlink notification.
- Risks: this header encodes many subtle protocol invariants. Lifetime helpers use explicit refcount discipline; some getters require RTNL or RCU. Timeout helpers guard overflow, and misuse can create long-lived address state bugs.
- Study notes: it is easiest to treat this as several sub-APIs in one file: address objects/refcounts, SLAAC/PIO handling, multicast/anycast management, and notifier/export helpers.
