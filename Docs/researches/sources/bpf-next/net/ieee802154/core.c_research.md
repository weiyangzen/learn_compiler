# Research: sources/bpf-next/net/ieee802154/core.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/core.c`
Core registration/lifecycle for `wpan_phy` devices and `wpan_dev` interfaces. Key symbols are the global RCU-protected `cfg802154_rdev_list`, `wpan_phy_new/register/unregister/free`, namespace migration via `cfg802154_switch_netns()`, netdevice notifier bookkeeping, and init/exit wiring for sysfs, legacy netlink, and nl802154. Dependencies span `cfg802154`, rtnetlink, device model, sysfs, and both netlink frontends; integration-wise this is the subsystem root object manager. Risks: mixed RTNL/RCU/waitqueue lifetime rules are dense, netns rollback is manual, and notifier handling must tolerate repeated `NETDEV_UNREGISTER`.
