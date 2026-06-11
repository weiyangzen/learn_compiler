# Research: sources/bpf-next/net/ipv6/addrconf_core.c

Source group: `group-004076-3da8ef910194`
Grouped report: `Docs/researches/groups/group-004076-3da8ef910194_research.md`

## `sources/bpf-next/net/ipv6/addrconf_core.c`
Purpose: small core/support layer used even when “full” IPv6 address configuration code is modular or partially unavailable. It provides address classification, notifier chains, exported well-known IPv6 constants, and final `inet6_dev` destruction.

Important symbols/configuration:
- `__ipv6_addr_type()` is the central visible address classifier. It distinguishes global unicast, multicast with scope, link/site local, ULA (`fc00::/7`), loopback, v4-compatible, v4-mapped, and unspecified.
- `inet6addr_chain` and `inet6addr_validator_chain` provide atomic and blocking notifier chains for address add/remove and validation hooks.
- Exported constants include `in6addr_loopback`, `in6addr_any`, link/interface/site-local all-nodes/all-routers groups.
- `in6_dev_finish_destroy()` is the last-stage `inet6_dev` destructor; actual free happens through RCU callback `in6_dev_finish_destroy_rcu()` after stat teardown.

Dependencies:
- Consumed by `addrconf.c` and other IPv6 subsystems through exported symbols.
- Depends on netdevice ref tracking (`netdev_put`), RCU, percpu SNMP allocations, and shared IPv6 header/type macros.

Integration role:
- It is the shared ABI-ish support surface for IPv6 address consumers: classifiers, notifier registration, and canonical constant addresses.
- It isolates destruction of `inet6_dev` objects from the large state machine in `addrconf.c`.

Risks:
- `__ipv6_addr_type()` semantics are foundational; mistakes ripple into bind checks, source selection, label matching, and routing scope handling.
- `in6_dev_finish_destroy()` warns and bails if the device is not marked dead; callers must complete teardown ordering correctly before dropping the last ref.

Study notes:
- Compare `__ipv6_addr_type()` with its call sites in `addrconf.c`, `addrlabel.c`, and `af_inet6.c`; many higher-level policy checks reduce to this classifier.
- The validator chain is blocking, which explains why `ipv6_add_addr()` distinguishes `can_block`.
