# Research: sources/bpf-next/net/6lowpan/core.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/core.c`
- Purpose: device registration and module lifecycle for 6LoWPAN. `lowpan_register_netdevice()` sets `ARPHRD_6LOWPAN`, lltype-specific `addr_len`, MTU, context table IDs, and `ndisc_ops`; unregister helpers wrap netdevice teardown.
- Integration: the notifier reacts to `NETDEV_UP/CHANGE/DOWN`; for IEEE 802.15.4 it synthesizes link-local IPv6 addresses from short addresses via `addrconf_ifid_802154_6lowpan()`, and on `DOWN` it clears all IPHC context active bits. Module init also initializes debugfs and requests NHC modules.
- Risks/study notes: short-address SLAAC is tightly constrained by PAN/short-address validity checks; notifier path depends on `__in6_dev_get()` already existing; autoload names are hardcoded, so missing codec modules reduce compression capability rather than failing the core.
